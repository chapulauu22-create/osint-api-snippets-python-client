# Free tools for image research

A curated page of tools for verifying photos, with working demos.

| | |
|---|---|
| Kind | Python API client |
| Widgets | Face search widget |
| Audience | analysts looking for open-source research tools |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from osint_api_snippets_python_client.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Limits

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Links

- Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.
- Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).
