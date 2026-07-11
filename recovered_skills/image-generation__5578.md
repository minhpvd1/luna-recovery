---
name: image-generation
description: >
  Configure and use Hermes image_generate tool — provider selection, prompt
  engineering, aspect ratios. Triggers on 'generate image', 'create image',
  'image generation', 'make picture'.
version: 1.2.0
lifecycle: active
tags: [image, generation, ai, art, visual]
related_skills: [comfyui, pixel-art, architecture-diagram]
tier: 3
priority: 50
pinned: false---

# Image Generation

Configure and use the Hermes image_generate tool for AI image creation.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: image generation


## Providers

| Provider | Quality | Speed | Cost |
|----------|---------|-------|------|
| FAL | High | Fast | $0.03-0.10/image |
| OpenAI (DALL-E) | High | Medium | $0.04-0.08/image |
| xAI (Grok) | Good | Fast | Included with plan |
| Local (ComfyUI) | Variable | Slow | Free |

## Usage

```
image_generate(prompt="a futuristic city at sunset, cyberpunk style")
```

## Prompt Engineering

### Structure

```
[Subject] + [Style] + [Details] + [Lighting] + [Mood]
```

### Examples

| Prompt | Quality |
|--------|---------|
| "a cat" | Basic — generic result |
| "a fluffy orange tabby cat sitting on a windowsill" | Better — specific |
| "a fluffy orange tabby cat sitting on a sunlit windowsill, soft bokeh background, warm golden hour light, photorealistic" | Best — detailed |

### Style Keywords

| Style | Keywords |
|-------|----------|
| Photorealistic | photorealistic, 8k, detailed, sharp focus |
| Digital art | digital art, concept art, artstation |
| Watercolor | watercolor, soft colors, painting |
| Anime | anime style, cel shading, vibrant |
| Minimalist | minimalist, clean, simple, flat design |
| Cinematic | cinematic, dramatic lighting, wide angle |

### Negative Prompts

Include what you DON'T want: "blurry, low quality, distorted, extra limbs, text, watermark"

## Aspect Ratios

| Ratio | Use Case |
|-------|----------|
| 1:1 | Profile pictures, icons |
| 16:9 | Landscape, banners, presentations |
| 9:16 | Mobile, stories, vertical |
| 4:3 | Standard photo |
| 3:2 | Classic photo |

## Configuration

```yaml
# In Hermes config
image_generation:
  default_provider: fal
  default_model: fal-ai/flux/dev
  default_size: 1024x1024
```

## Prompt Templates

### Portrait

```
[Subject] portrait, [style], [lighting], [mood]

Example: "Professional headshot of a young woman, studio lighting, confident expression, sharp focus, 8k quality"
```

### Landscape

```
[Scene], [time of day], [weather], [style], [mood]

Example: "Mountain valley at golden hour, dramatic clouds, cinematic wide angle, peaceful atmosphere"
```

### Product

```
[Product] on [surface], [lighting], [angle], [background]

Example: "Silver watch on marble surface, soft studio lighting, 45-degree angle, clean white background"
```

### Abstract

```
[Concept] visualization, [style], [colors], [composition]

Example: "Neural network visualization, cyberpunk style, neon blue and purple, fractal patterns"
```

### Character

```
[Character description], [pose], [style], [environment]

Example: "Cyberpunk samurai standing on rooftop, neon city background, anime style, dramatic lighting"
```

## Negative Prompt Library

| Category | Negative Prompts |
|----------|-----------------|
| Quality | blurry, low quality, pixelated, jpeg artifacts, noise |
| Anatomy | extra limbs, extra fingers, deformed, mutated, bad anatomy |
| Text | text, watermark, signature, logo, copyright |
| Style | cartoon, anime, 3d render (when wanting photo) |
| Composition | cropped, out of frame, cut off, partial |

## Batch Generation

```python
def generate_batch(prompts: list, style: str = "") -> list:
    """Generate multiple images with consistent style."""
    results = []
    
    for prompt in prompts:
        full_prompt = f"{prompt}, {style}" if style else prompt
        result = image_generate(prompt=full_prompt)
        results.append(result)
    
    return results
```

## Style Consistency

To maintain consistent style across multiple images:

1. Use the same style keywords in every prompt
2. Use the same aspect ratio
3. Use the same model/provider
4. Reference previous images: "in the same style as [description]"

## Pitfalls

1. Provider availability — not all providers have API keys configured. Check with `hermes status`.
2. Cost accumulation — each image costs money. Batch similar requests.
3. Prompt length — very long prompts may be truncated. Keep under 200 words.
4. Aspect ratio limits — some providers don't support all ratios. 1:1 and 16:9 are universally supported.
5. NSFW filtering — most providers filter NSFW content. Don't waste prompts on restricted content.
6. Iteration — first generation rarely perfect. Plan for 3-5 iterations per concept.
- **Output quality varies by model** — same prompt, different results. Always preview before delivering.
- **Large files crash** — break into chunks if >100KB output. Check file size after generation.

## Verification

```bash
# Check image generation config
hermes status 2>/dev/null | grep -i image || echo "Check hermes status for image generation"

# Check FAL API key
grep -q "FAL" ~/.hermes/.env 2>/dev/null && echo "✅ FAL: configured" || echo "⚠️ FAL: not configured"
```

## Cross-References

- comfyui — local image generation with ComfyUI
- pixel-art — pixel art generation with specific palettes
- architecture-diagram — diagram generation

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

