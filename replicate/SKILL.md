---
name: replicate
description: Discover and run AI models via Replicate API. Use when generating images with FLUX/SDXL, running AI models, or needing alternatives to Gemini for image generation.
license: MIT
metadata:
  author: replicate
  version: "1.0.0"
  organization: Replicate
  source: https://github.com/replicate/skills
  security_audit: PASSED — Official Replicate team, MIT license, API calls to replicate.com only
---

# Replicate — AI Model Discovery & Execution

## When to Use

Use this skill when:
- Generating images with FLUX, SDXL, or other models (alternative to Gemini)
- Running any AI model via API
- Comparing models for a specific task
- Need a model that better respects prompts (e.g., "no logo" instruction)

## Key Resources

- Reference docs: https://replicate.com/docs/llms.txt
- HTTP API schema: https://api.replicate.com/openapi.json
- MCP server: https://mcp.replicate.com

## Standard Workflow

1. **Select model** from official collections
2. **Get metadata** via API
3. **Submit prediction** with input parameters
4. **Poll for completion** (or use webhooks)
5. **Process output** (URLs expire after 1 hour — save to storage)

## API Usage

### Run a Model
```typescript
const response = await fetch('https://api.replicate.com/v1/predictions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${process.env.REPLICATE_API_TOKEN}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'black-forest-labs/flux-schnell',
    input: {
      prompt: 'Modern luxury apartment in CDMX, 4:5 aspect ratio, photorealistic',
      aspect_ratio: '4:5',
      num_outputs: 1,
    },
  }),
});
```

### Poll for Result
```typescript
async function waitForPrediction(id: string): Promise<Prediction> {
  while (true) {
    const res = await fetch(`https://api.replicate.com/v1/predictions/${id}`, {
      headers: { 'Authorization': `Bearer ${process.env.REPLICATE_API_TOKEN}` },
    });
    const prediction = await res.json();
    if (['succeeded', 'failed', 'canceled'].includes(prediction.status)) {
      return prediction;
    }
    await new Promise(r => setTimeout(r, 1000));
  }
}
```

### Synchronous (Fast Models)
```typescript
// For fast models like flux-schnell, use Prefer: wait
const response = await fetch('https://api.replicate.com/v1/predictions', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${process.env.REPLICATE_API_TOKEN}`,
    'Content-Type': 'application/json',
    'Prefer': 'wait',
  },
  body: JSON.stringify({ model: 'black-forest-labs/flux-schnell', input: { prompt: '...' } }),
});
// Response includes output directly
```

## Model Selection

### Image Generation (PropAds Use Cases)
| Model | Speed | Quality | Prompt Adherence |
|-------|-------|---------|-----------------|
| `flux-schnell` | Fast | High | Very High |
| `flux-dev` | Medium | Very High | Very High |
| `flux-pro` | Slow | Excellent | Excellent |
| `sdxl` | Medium | High | High |

### Best Practices
- Use **official collections** to find models
- Official models are always running (no cold starts)
- Community models may have longer boot times
- Validate inputs against model schemas
- Use HTTPS URLs for file inputs
- Output URLs expire after 1 hour — save to Supabase Storage

## PropAds Integration Notes

- FLUX models respect "no logo" prompts much better than Gemini
- Use `aspect_ratio: '4:5'` for Feed format (1080x1350)
- Use `aspect_ratio: '9:16'` for Stories format (1080x1920)
- Always save outputs to Supabase Storage immediately (URLs expire)

## References

- https://replicate.com/docs
- https://github.com/replicate/skills
