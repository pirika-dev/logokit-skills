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

### Step 3: Download Assets

```bash
# Download specific asset type
curl -o logo.png \
  https://api.logokit.app/v1/downloads/{jobId}/{candidateId}/square \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"

# List all downloadable assets with signed URLs
curl https://api.logokit.app/v1/downloads/{jobId}/{candidateId} \
  -H "Authorization: Bearer $LOGOKIT_API_KEY"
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

**Base assets** (always available):
- `square` - Square logo (1024x1024 PNG)
- `wordmark` - Wordmark logo (PNG)
- `trimmed` - Trimmed logo, transparent padding removed (PNG)
- `svg` - Vector logo (SVG)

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
5. **Present results** - show the user the available asset types and ask which they'd like to download.
6. **Handle 402 gracefully** - if credits are insufficient, direct the user to https://logokit.app to purchase more.
