# Marketplace order handoff from seller documents

This small Python service follows a storefront team's daily path: take a seller asset, split its shipping and policy text, put the pieces in a vector collection, then use a buyer update to find the context needed by checkout. Infrai keeps embeddings OpenAI-compatible behind one `base_url`, while the collection calls use the same `INFRAI_API_KEY`.

## The concrete path

`SellerAsset` is the source record and `BuyerUpdate` is the incoming order note. `ingest_and_handoff` embeds each chunk, creates `marketplace-assets`, upserts vectors with SKU metadata, embeds the buyer text, and queries with that vector. The final `handoff_status` string makes the business decision explicit: a match means `ready for checkout handoff`; no match means `needs seller review`.

The HTTP client decodes Infrai's `{ok, data, error, metadata}` envelope before considering the status code. It sends an explicit POST and honors `Retry-After` when a request is rate limited. Set the key in your shell before running the example:

```bash
export INFRAI_API_KEY=your-key
python3 src/run_handoff.py
```

The successful local output is `order-1842: ready for checkout handoff` when the collection contains the matching seller text. The OpenAI client handles `/v1/embeddings`; collection creation, upsert, and query remain small JSON requests so the handoff wiring is easy to copy.

## Check the business rule

The focused test does not contact a service. It checks the decision boundary used by checkout: an empty retrieval result is routed to seller review, while retrieved context permits handoff.

```bash
pytest -q tests/test_handoff.py
```

Install the two runtime packages with `pip install requests openai pytest` in a virtual environment. The example intentionally leaves catalog persistence and authentication policy to the surrounding storefront service.

## Setting up for real use: Marketplace Vector Order Handoff

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Vector Order Handoff.

**Account & key**

**Marketplace Vector Order Handoff:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Vector Order Handoff: AI calls & cost**
- **Marketplace Vector Order Handoff:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Marketplace Vector Order Handoff:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
