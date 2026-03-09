---
name: logokit
description: "Generate AI-powered logos via the LogoKit API. Use when the user asks to create a logo, brand identity, or icon for their project."
---

# LogoKit - AI Logo Generation

Generate professional logos through the LogoKit API. This skill handles the full workflow: creating a logo generation job, polling for completion, and downloading the final assets.

## Prerequisites

- A LogoKit API key (obtain from the LogoKit dashboard at https://logokit.app)
- Credits purchased on the dashboard (1 logo generation = 1 credit)

## Configuration

Set the API key as an environment variable:

```bash
export LOGOKIT_API_KEY="lk_your_api_key_here"
```

Or pass it directly in the Authorization header.

## API Base URL

```
https://api.logokit.app
```

## Workflow

### Step 0: Check Credit Balance

Before generating, check if the user has enough credits:

```bash
curl https://api.logokit.app/v1/credits \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"
```

**Response:**
```json
{
  "credits": 10,
  "purchaseUrl": "https://logokit.app",
  "apiVersion": "v1"
}
```

If `credits` is 0, **stop and tell the user**: "クレジットがありません。こちらからクレジットを購入してください: https://logokit.app"

### Step 1: Create a Logo Generation Job

```bash
curl -X POST https://api.logokit.app/v1/logo-jobs \
  -H "Authorization: Bearer $LOGOKIT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "brandName": "Acme Corp",
    "category": "SaaS",
    "style": "Minimal",
    "color": { "type": "auto" },
    "markType": "IconWordmark"
  }'
```

**Response (201):**
```json
{
  "jobId": "job_abc123",
  "state": "pending",
  "createdAt": "2026-01-01T00:00:00.000Z",
  "apiVersion": "v1"
}
```

### Step 2: Poll for Completion

```bash
curl https://api.logokit.app/v1/logo-jobs/{jobId} \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"
```

Poll every 3-5 seconds. The job progresses through states: `pending` → `processing` → `completed`.

**Response when completed:**
```json
{
  "job": {
    "jobId": "job_abc123",
    "state": "completed",
    "progress": 100,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "input": { "brandName": "Acme Corp", "..." : "..." },
    "candidates": [
      {
        "candidateId": "cand_xyz",
        "assets": {
          "squarePng": "https://...",
          "wordmarkPng": "https://...",
          "trimmedPng": "https://...",
          "svg": "https://..."
        }
      }
    ]
  },
  "apiVersion": "v1"
}
```

### Step 3: List Available Assets

```bash
curl https://api.logokit.app/v1/downloads/{jobId}/{candidateId} \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"
```

**Response:**
```json
{
  "jobId": "job_abc123",
  "candidateId": "cand_xyz",
  "assets": [
    { "type": "square", "filename": "square.png", "url": "https://...", "category": "base", "description": "Square logo (1024x1024)" },
    { "type": "wordmark", "filename": "wordmark.png", "url": "https://...", "category": "base", "description": "Wordmark logo" },
    { "type": "svg", "filename": "logo.svg", "url": "https://...", "category": "base", "description": "Vector logo (SVG)" }
  ],
  "apiVersion": "v1"
}
```

Note: Available assets vary per candidate. Not all candidates include `trimmed` or `svg`.

### Step 4: Download All Assets

There is no bulk download endpoint. Download each asset individually by type:

```bash
# Download a single asset
curl -o logo-square.png \
  https://api.logokit.app/v1/downloads/{jobId}/{candidateId}/square \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"
```

**To download all assets for a candidate**, iterate over the asset list from Step 3:

```bash
# Example: download all assets into a directory
mkdir -p logos/{brandName}
for asset in square wordmark trimmed svg; do
  curl -sf -o "logos/{brandName}/${asset}.png" \
    "https://api.logokit.app/v1/downloads/{jobId}/{candidateId}/${asset}" \
    -H "Authorization: Bearer $LOGOKIT_API_KEY" \
    && echo "Downloaded ${asset}" \
    || echo "Skipped ${asset} (not available)"
done
```

## Brand Brief Parameters

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `brandName` | string | Yes | Brand name (1-100 chars) |
| `category` | enum | Yes | `SaaS`, `Restaurant`, `Personal`, `EC`, `Creator`, `Other` |
| `style` | enum | Yes | `Minimal`, `Bold`, `Playful`, `Elegant`, `Tech`, `Retro` |
| `color` | object | Yes | Color config (see below) |
| `markType` | enum | Yes | `Wordmark`, `IconWordmark` |
| `tagline` | string | No | Tagline (max 200 chars) |
| `keywords` | string[] | No | Up to 3 keywords (each max 50 chars) |
| `ngItems` | string | No | Things to avoid (max 500 chars) |

### Color Configuration

```json
// Auto - let AI choose
{ "type": "auto" }

// Named palette
{ "type": "palette", "value": "ocean" }

// Specific hex color
{ "type": "hex", "value": "#FF5733" }
```

## Asset Types

**Base assets** (availability varies per candidate):
- `square` - Square logo (1024x1024 PNG)
- `wordmark` - Wordmark logo (PNG)
- `trimmed` - Trimmed logo, transparent padding removed (PNG) — may not be present
- `svg` - Vector logo (SVG) — may not be present

**Derivative assets** (generate on demand):
- `favicon_16` - Favicon 16x16
- `favicon_32` - Favicon 32x32
- `og_image` - Open Graph image (1200x630)
- `og_image_with_text` - OG image with brand text
- `twitter_card` - Twitter card image

## Error Handling

| Status | Meaning | Action |
|--------|---------|--------|
| 400 | Invalid request / validation error | Fix request body |
| 402 | Insufficient credits | Tell user to purchase credits at https://logokit.app |
| 403 | Forbidden / insufficient scope | Check API key permissions |
| 429 | Rate limited | Wait and retry (check `Retry-After` header) |
| 503 | Service unavailable | Retry after a few seconds |

## Guidelines for AI Agents

1. **Ask the user** for brand name and preferences before generating. If not specified, suggest reasonable defaults.
2. **Default to** `"color": { "type": "auto" }` and `"markType": "IconWordmark"` unless the user specifies otherwise.
3. **Infer category and style** from context (e.g., a restaurant project → `Restaurant` category).
4. **Poll patiently** - logo generation takes 15-60 seconds. Poll every 5 seconds and inform the user it's in progress.
5. **Download all assets by default** - after generation completes, list assets (Step 3) and download all available ones. Save into a `logos/{brandName}/` directory. No need to ask which to download unless the user specifies.
6. **Handle missing assets** - not all candidates have `trimmed` or `svg`. Skip gracefully if an asset returns 404.
7. **Always check credits first** - call `GET /v1/credits` before generating. If credits are 0, tell the user to purchase at the `purchaseUrl` returned in the response. Do NOT attempt generation with 0 credits.
8. **Handle 402 gracefully** - if credits are insufficient despite the check, direct the user to https://logokit.app to purchase more.
