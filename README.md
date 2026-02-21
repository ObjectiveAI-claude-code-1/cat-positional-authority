# cat-positional-authority

A scalar function that evaluates how much compositional authority a cat commands by virtue of where it sits in a photograph's frame.

## Overview

Every photograph has an invisible architecture — axes of symmetry, zones of visual weight, corridors where the human eye naturally travels. When a cat appears in a photograph, its relationship to this hidden architecture determines whether the image feels like it belongs to the cat, or whether the cat merely happens to be in it.

`cat-positional-authority` formalizes that judgment. Given an image containing a cat, it produces a single score between 0 and 1 that captures how much positional authority the cat holds within the frame. This is not a measure of size, clarity, or beauty — it is purely a measure of placement.

- **Score near 1**: The cat owns the frame. Its position feels deliberate, dominant, and inevitable, as though the photographer composed the entire image in service of the cat's presence.
- **Score near 0**: The cat has been marginalized — pushed to the periphery, tucked into a corner, or stranded in a region where the eye does not naturally rest. The cat is present, but not in command.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | `image` | Yes | A photograph containing at least one cat. May be of any resolution, aspect ratio, or style. |

The image is the entirety of what the function considers. There are no supplementary parameters, no metadata about the photographer's intent, and no bounding boxes provided in advance. The function looks at the image as a viewer would — holistically — and determines from the visual information alone whether the cat holds a position of authority.

## Output

A scalar floating-point value in the range [0, 1], representing the cat's positional authority within the frame.

| Score Range | Interpretation |
|-------------|----------------|
| 0.8 - 1.0 | The cat dominates the composition from a position of unmistakable authority. |
| 0.5 - 0.8 | The cat is reasonably well-placed but does not fully command the frame. |
| 0.2 - 0.5 | The cat's placement is weak — partially marginalized or compositionally adrift. |
| 0.0 - 0.2 | The cat is pushed to the periphery; its placement feels accidental and careless. |

## What It Evaluates

The score emerges from three fundamental qualities, each capturing a different dimension of what it means for a position to carry authority.

### 1. Focal Proximity

How close the cat is to the natural focal zones of the frame — the geometric center, rule-of-thirds intersections, and golden ratio points. These zones are rooted in centuries of artistic practice and in the perceptual habits of human vision. A cat at or near one of these compositionally powerful zones inherits the attention-gathering force that the zone carries. A cat adrift in a compositionally neutral region — far from any recognized focal point — lacks this foundational advantage.

Focal proximity does not demand pixel-level precision. It asks whether the cat's position coincides with the places in the frame where attention naturally gathers.

### 2. Peripheral Avoidance

The degree to which the cat avoids the edges, borders, and corners of the frame. The margins of an image are compositional dead zones — subjects placed there feel accidental, transient, and forgotten. A cat pressed against a border, cropped by an edge, or tucked into a corner reads as careless or incidental placement.

This is distinct from focal proximity: a cat can be away from the edges yet still not near a strong focal point, occupying a compositional no-man's-land. But avoiding the periphery is a necessary condition for positional authority — it ensures the cat is not marginalized.

### 3. Compositional Gravity

The most nuanced quality. Compositional gravity asks whether the cat's position creates a visual center of mass that organizes the entire image around it. Does the cat feel like the anchor of the frame — the point toward which the viewer's attention is pulled and around which everything else arranges itself?

A cat can sit at a strong focal point and still lack gravity if competing elements, open space, or visual noise dilute its hold on the viewer's eye. Conversely, a cat in an unconventional position can radiate extraordinary gravity if the surrounding composition funnels attention toward it through leading lines, negative space, or visual framing. This quality captures the holistic, intuitive judgment of whether the image feels like it was made for this cat.

## Use Cases

- **Content curation and social media**: Use positional authority as a ranking signal to surface cat photographs where the cat dominates the composition, elevating images that feel purposeful and well-composed.
- **Photography feedback and education**: Provide aspiring photographers with concrete compositional feedback — a photo may be well-lit with an adorable cat, but a low positional authority score reveals something specific about framing and subject placement.
- **Dataset quality assessment**: Filter computer vision training datasets for images where cats are prominently and deliberately placed, ensuring training data features cats as true subjects rather than incidental background elements.
- **Automated photo selection**: Help users sort through dozens of similar cat photos to find the frames where the cat looks like it was meant to be there — where placement, not just expression or lighting, makes the image feel right.

## Philosophy

Positional authority captures a principle that is intuitive yet underexamined: where a subject sits in the frame matters just as much as how large it is. A modestly sized cat in a powerful position can dominate a frame more convincingly than a larger cat awkwardly placed at the margins. The function asks not what is in the photograph, but how what is in it has been placed — and whether that placement makes the image belong to the cat, or the cat merely belong to the image.