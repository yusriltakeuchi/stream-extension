# stream-extension

Community-maintained JSON extension manifests (`schema_version: 1`) containing curated direct live streams and platform definitions for compatible stream players.

## Manifests

| File | Category | Description |
| :--- | :--- | :--- |
| [`creator-live-platforms.json`](./creator-live-platforms.json) | Live Creator Platforms | Multi-platform creator stream definitions resolved via compatible backend API (`http://localhost:8000/api/v1` for local dev). |
| [`science-and-test-streams.json`](./science-and-test-streams.json) | Science & Reference Feeds | Publicly accessible HLS (`.m3u8`) feeds including NASA TV and reference test streams with zero backend dependency. |

## Usage

### Local Preview

```bash
python3 -m http.server 9000
```

Import the desired URL in your client:
- Creator platforms pack: `http://localhost:9000/creator-live-platforms.json`
- Science & reference feeds: `http://localhost:9000/science-and-test-streams.json`

### Hosting via Git

1. Push this directory to a public Git repository.
2. When deploying your backend API to production, update `resolver.endpoint_base_url` in `creator-live-platforms.json` to your HTTPS API URL.
3. Import using the raw Git URL (`https://raw.githubusercontent.com/<user>/<repo>/main/<file>.json`).
