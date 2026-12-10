# Gemini Scraper

[![Gemini Scraper by cloro](https://github.com/cloro-dev/gemini-scraper/blob/main/gemini-scraper-hero-image.png)](https://cloro.com/gemini/?utm_source=github)

[![cloro](https://img.shields.io/badge/Powered%20by-cloro-blue?style=for-the-badge)](https://cloro.com/)

The [Gemini scraper](https://cloro.com/gemini/?utm_source=github) by cloro is an API that returns Google Gemini's answers and the sources behind them as structured JSON: the answer text and markdown, and every grounded source with position, label and description. You run no browser and no proxies.

## How do you scrape Gemini answers and their sources?

1. Get an API key at [cloro.com](https://cloro.com/?utm_source=github&utm_medium=readme).
2. POST a prompt to `https://api.cloro.dev/v1/monitor/gemini`.
3. Read the parsed fields from the JSON response.

Gemini runs on a separate domain from Google Search, so it is a different scraping problem from AI Mode or AI Overview even though all three are Google surfaces. The grounded sources panel is what cloro parses; the answer text alone is available from the model API and is not what this endpoint is for.

### Request sample (Python)

```python
import requests

payload = {
    'prompt': 'how do AI visibility tracking tools work',
    'country': 'US',
    'include': {'markdown': True},
}

response = requests.post(
    'https://api.cloro.dev/v1/monitor/gemini',
    headers={'Authorization': 'Bearer YOUR_API_KEY'},
    json=payload,
)

print(response.json())
```

### Request sample (cURL)

```bash
curl -X POST https://api.cloro.dev/v1/monitor/gemini \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "how do AI visibility tracking tools work", "country": "US"}'
```

Node.js and async/webhook examples are in the [endpoint documentation](https://cloro.com/docs/api-reference/endpoint/monitor-gemini).

### Request parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `prompt`\* | The query or question (1-10,000 characters) | – |
| `country`\* | Country code for localized results (`US`, `GB`, `DE`) | – |
| `state` | US state code for finer localization | – |
| `include.markdown` | Return the answer as Markdown | `false` |
| `include.html` | Return a URL to the full HTML (expires after 24h) | `false` |
| `include.rawResponse` | Return the unparsed upstream payload | `false` |

\* Required

## What data does the Gemini scraper return?

```json
{
  "success": true,
  "result": {
    "text": "AI visibility tracking tools run scheduled prompts against AI engines and parse...",
    "sources": [
      { "position": 1, "url": "https://example.com/geo-guide", "label": "Example GEO Guide", "description": "How AI visibility tools collect data..." }
    ],
    "markdown": "AI visibility tracking tools run scheduled prompts..."
  }
}
```

Alongside `text` and `markdown`:

1. **`sources`**: the grounded sources panel, with position, label and description per source.
2. **`citationPills`**: inline citation chips where the answer carries them.
3. **`places`**: the place cards Gemini renders for lodging and local answers, with name, link, rating, reviews, type, description and price.
4. **`shoppingCards`**: the product cards Gemini shows on shopping answers, with price, old price, store, store link, rating, reviews, images and Google Shopping product IDs.
5. **`rawResponse`**: the unparsed upstream payload.

Gemini returns a narrower structure than AI Mode or ChatGPT.

Full field-level schemas are in the [endpoint reference](https://cloro.com/docs/api-reference/endpoint/monitor-gemini).

## Use cases

- **Brand monitoring on Google's assistant surface**, which is distinct from AI Mode and AI Overview.
- **Grounding research**: which domains Gemini treats as authoritative on a question.
- **Cross-engine comparison**: run the same prompt across Gemini, ChatGPT and Google AI Mode and compare source overlap.
- **Content validation**: check whether Gemini describes your product correctly, not just whether it names you.

## FAQ

### How is this different from the Gemini API?

The model API returns generated text. This returns what the Gemini product shows, including the grounded sources panel, which is the part that matters for visibility work.

### Which service returns Gemini responses as structured JSON?

cloro's Gemini scraper returns them as JSON from one POST to `https://api.cloro.dev/v1/monitor/gemini`: the answer in `text`, the grounded sources in `sources`, and `citationPills`, `places` and `shoppingCards` when the answer carries them, with `markdown` and `rawResponse` on request. A request costs 4 credits async, plus 2 for a sync request and 2 for a US `state` ([pricing](https://cloro.com/docs/guides/providers)). The Gemini API's [structured output](https://aistudio.google.com/docs/structured-output) makes the model write its own answer as JSON that follows a schema you give it. That answer comes from your API call, so it does not include what the Gemini app showed: its sources panel, place cards and shopping cards.

### Is Gemini the same as Google AI Mode?

No. AI Mode sits inside Google Search and is reached with `udm=50`; Gemini is a separate product on its own domain, with its own citation behavior.

### Is scraping Gemini allowed?

cloro reads publicly visible responses. Check your own jurisdiction and terms.

### Does it support geo-targeting?

Yes, via `country` and `state`.

## Learn more

- **Endpoint reference:** [cloro.com/docs](https://cloro.com/docs/api-reference/endpoint/monitor-gemini)
- **Product page:** [cloro.com/gemini](https://cloro.com/gemini/)

## Other cloro scrapers

[AI Mode](https://cloro.com/ai-mode/) · [AI Overview](https://cloro.com/ai-overview/) · [Bing AI Mode](https://cloro.com/bing-ai-mode/) · [Bing Search](https://cloro.com/bing-search-api/) · [ChatGPT](https://cloro.com/chatgpt/) · [Google Search](https://cloro.com/google-search/) · [Google News](https://cloro.com/google-news/) · [Meta AI](https://cloro.com/meta-ai/)

## Contact us

Questions or support: [ask the docs AI assistant](https://cloro.com/docs/?assistant).
