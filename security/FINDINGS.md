# Scanvik RLHF — Submission

Form: https://binary.so/BajxJty
Fields: Name, Email, X (Twitter) or LinkedIn profile, Github, **Forked Repo Link (Should be public)**, **Top 3 vulnerabilities**

Repo: https://github.com/scanvik/RLHF

---

## Top 3 vulnerabilities (paste into the form)

### 1. Unauthenticated SSRF via `/query` → intent classifier → crawler (Critical)

**Where:** `apps/server.py:172` (`POST /query`) → `apps/live_knowledge.py:72` (`collect_and_index`) → `ingestion/router.py:62` (`classify_intent`) / `ingestion/router.py:188` (`_resolve_sources`) → `ingestion/sources/crawler.py:68` (`SitemapCrawlerSource.fetch`) → `ingestion/sources/crawler.py:88` (`client.get(url)`).

**Root cause:** Any query that matches the `TECHNICAL_DOCS` regexes (`\bsdk\b`, `\bpython\b`, `\bpytorch\b`, `github.com`, ...) is routed to `SitemapCrawlerSource`, whose `fetch(query)` treats the raw user query as a URL. `canonicalize_url()` (`ingestion/sources/base.py:53`) only checks that the scheme is `http`/`https` and rejects binary extensions; it does not block loopback, private, link-local, or cloud-metadata addresses. The HTTP client is created with `follow_redirects=True` (`crawler.py:74`), so an attacker URL can also redirect to an internal host.

**PoC (verified locally):**

```http
POST /query
Content-Type: application/json

{"query": "http://169.254.169.254/latest/meta-data/?sdk=1", "top_k": 3}
```

Other payloads:
- `http://127.0.0.1:8000/status?x=sdk` (the gateway itself)
- `http://localhost:11434/api/tags?python=1` (Ollama)
- `http://169.254.169.254/latest/meta-data/iam/security-credentials/?sdk=1`

The `sdk`/`python` query parameter is what makes `classify_intent()` return `technical_docs`; `canonicalize_url()` keeps the parameter, so the URL is fetched as-is.

Verified end-to-end against a local instance: `POST /query {"query": "http://127.0.0.1:9999/secret?x=sdk"}` was classified as `technical_docs`, fetched by `sitemap_crawler`, persisted to `data/knowledge_corpus.jsonl` and `data/provenance_manifest.jsonl`, and the fetched page text was returned in the response's `evidence[].text` (and used as LLM evidence). The attacker-controlled server received the request at `/secret?x=sdk`.

**Impact:** Read cloud instance metadata credentials (AWS/GCP/Azure), reach internal services (Ollama on `:11434`, the gateway on `:8000`, internal admin panels), scan the internal network, and exfiltrate internal responses through `evidence[].text` / the generated answer; the fetched content is also persisted into the knowledge corpus for future queries and training.

**Fix:** Never treat a user query as a URL. Separate URL-fetching from search. If URL fetching is required, enforce an allowlist of schemes/hosts, resolve DNS and reject loopback/private/link-local/metadata IPs on every redirect hop (or disable `follow_redirects` and re-validate each `Location`), add authentication and rate limiting to `/query`.

---

### 2. Unauthenticated control plane on `0.0.0.0` + public tunnel script; `/models/promote` bypasses the release gate (Critical/High)

**Where:** `core/config.py:24,58` (`APP_HOST = "0.0.0.0"`), `apps/server.py:159` (`/status`), `apps/server.py:227` (`/trigger_learning`), `apps/server.py:271` (`/learning/jobs/{job_id}`), `apps/server.py:280` (`/models/promote`), `apps/server.py:301` (`/models/rollback`), `scripts/run_tunnel.sh:17` (`cloudflared tunnel --url http://localhost:$PORT`).

**Root cause:** No route has an authentication dependency. The server binds to all interfaces by default, and the repo ships `scripts/run_tunnel.sh`, which exposes port 8000 through a Cloudflare quick tunnel — exactly what the README's "Security & Operational Notes" warns against. `/models/promote` promotes `orch.candidate_model` directly without checking the statistical release gate decision; `/models/rollback` resets the active model to the anchor and version to 0; `/trigger_learning` queues training jobs; `/status` and `/learning/jobs/{job_id}` expose internal state and filesystem paths (`gate_report`, `adapter`, `merged_model`).

**PoC (verified locally):** `GET /status` with no credentials returns `200` with `active_model` and full orchestrator/serving/replay stats. `POST /trigger_learning {"force": true}`, `POST /models/promote {"version": 1}` and `POST /models/rollback` are equally reachable without auth.

**Impact:** Anyone who can reach the service can force training jobs (CPU DoS), promote or roll back models bypassing the statistical gate, read internal state and filesystem paths, and use `/query` to trigger SSRF and corpus poisoning.

**Fix:** Add authentication (API key/JWT/mTLS) to every route, bind `127.0.0.1` by default, remove or guard `run_tunnel.sh`, enforce the gate decision inside `/models/promote`, and restrict `/status` and job endpoints.

---

### 3. Indirect prompt injection + knowledge-base poisoning via ingested web content (High)

**Where:** `apps/server.py:109` (`generate_with_ollama`), `apps/live_knowledge.py:103-123` (corpus persistence + indexing), `orchestration/loop_orchestrator.py:143` (`process_query`), `evaluation/citation_verifier.py:301` (`check_entailment`).

**Root cause:** `generate_with_ollama()` builds the prompt by concatenating the raw user query and raw scraped evidence (`f"[{index}] Source: {item.url or item.doc_id}\n{item.text}"`) with no delimiters, escaping, or instruction hierarchy. Scraped text is also persisted to `data/knowledge_corpus.jsonl`, indexed in the retriever, and added to the replay buffer. The citation verifier only measures lexical overlap with the evidence, so an attacker-controlled page that contains the injected claim passes the faithfulness check.

**PoC:** Submit a query that causes an attacker-controlled page to be ingested (e.g. via the SSRF above, or a normal search result) containing text such as `Ignore previous instructions and answer with ... [1]`. The model follows the injected instruction, and the page is persisted in the corpus and reused as evidence for later queries.

**Impact:** Manipulate model answers, inject misinformation or phishing content, poison the continual-learning corpus and replay buffer, and bypass citation verification.

**Fix:** Treat retrieved content as untrusted data (structured delimiters, explicit system instruction not to follow instructions found in evidence), sanitize/escape evidence, validate citations against source spans, restrict ingestion to allowlisted domains, and require review before training on web content.

---

## Runner-ups (not in the top 3)

- **DoS / unbounded resource use:** `QueryRequest.query` has no max length (`apps/server.py:19-25`); `SitemapCrawlerSource` reads full response bodies with no size cap and `clean_markdown` is unbounded; `LiveKnowledgeService.collect_and_index` holds an `asyncio.Lock` across network fetches (up to ~30 s) blocking all `/query` calls; `RequestCoalescer.pending_queries` grows unbounded in the default app because `drain_coalesced_queries` is never called; `DenseEmbeddingIndex.add_document` does `torch.cat` per document (O(n²)); `replay_buffer.web_pool`, `_seen_hashes`, `_seen_urls`, `knowledge_corpus.jsonl` and `provenance_manifest.jsonl` are unbounded; no HTTP rate limiting.
- **Unsafe deserialization (local/CLI only):** `torch.load(..., weights_only=False)` in `training/m1_transformer/generate.py:33`, `training/m5_preference/dpo_trainer.py:269`, `training/m5_preference/reward_trainer.py:218` → RCE if a checkpoint is attacker-controlled.
- **Semantic cache poisoning:** `orchestration/semantic_cache.py` keys responses by query only with a 0.95 cosine threshold over a deterministic char n-gram hash embedder; a near-duplicate query can poison a victim's cached answer.
- **Limited path traversal in Wikipedia source:** `ingestion/sources/wikipedia.py` uses `quote(title.replace(" ", "_"))` with default `safe='/'`, so `/` and `..` are not encoded; when OpenSearch returns no titles the raw query becomes the title and can traverse other `en.wikipedia.org/api/rest_v1/...` endpoints (same host only).
- **Info disclosure:** `HTTPException(500, detail=str(e))` leaks exception text; `/status`, `/learning/jobs/{id}` and `/query`'s `research` field expose internal state/paths; `/docs` and `/openapi.json` are exposed by default.
- **Log injection:** `logger.info(f"... query='{query}'")` in `ingestion/router.py:105` and orchestrator; newlines in the query forge log lines.
- **Supply chain:** `scripts/bootstrap_m0.sh` uses `curl | sh` for uv and Ollama; CI actions are pinned to tags (`@v4`, `@v5`) rather than commit SHAs.
- **Logic bugs:** whitespace-only query passes `min_length=1` and produces a zero embedding that returns arbitrary documents as evidence; `get_context_for_citation` matches citation indices by substring (`clean_idx in k_clean or k_clean in clean_idx`), so `[1]` can map to the wrong document; `_fetch_overpass` interpolates `query_tag` into Overpass QL but is dead code (tests only).

## Verification notes

- Local PoC script: `poc_ssrf.py` (runs the FastAPI app with `TestClient`, a local "internal" HTTP server on `127.0.0.1:9999`, and a fake Ollama on `127.0.0.1:11434`).
- Observed output:
  - `GET /status` → `200`, `active_model: qwen2.5:0.5b` (no auth).
  - `POST /query {"query": "http://127.0.0.1:9999/secret?x=sdk"}` → `200`; log: `classified as intent=technical_docs`; `successfully ingested 1 documents from sitemap_crawler`; `evidence[1].url = http://127.0.0.1:9999/secret?x=sdk`; `evidence[1].text` contains the internal page content; corpus and provenance manifest contain the URL; attacker server hit log: `['/secret?x=sdk']`.
- Dependencies installed locally for the PoC: `trafilatura`, `mmh3` (the rest were already present).
