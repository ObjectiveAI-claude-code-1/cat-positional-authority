# Cat Positional Authority: The Geometry of Presence

## Purpose

Every photograph has an invisible architecture. Before a single subject enters the frame, lines of force already exist — axes of symmetry, zones of visual weight, corridors where the human eye naturally travels. When a cat appears in a photograph, its relationship to this hidden architecture determines something profound: whether the image feels like it belongs to the cat, or whether the cat merely happens to be in it.

The purpose of the *cat-positional-authority* function is to evaluate this relationship. Given an image containing a cat, the function produces a single score between 0 and 1 that captures how much compositional authority the cat commands by virtue of where it sits in the frame. This is not a measure of size, clarity, or beauty. It is a measure of placement — of whether the cat's position within the image's geometry makes it the gravitational center of the composition, the thing around which everything else orbits.

A score near 1 means the cat owns the frame. Its position feels deliberate, dominant, and inevitable, as though the photographer composed the entire image in service of the cat's presence. A score near 0 means the cat has been marginalized — pushed to the periphery, tucked into a corner, or stranded in a region of the frame where the eye does not naturally rest. The cat is present, but it is not in command.

This distinction matters because positional authority is one of the most intuitive yet underexamined dimensions of photographic composition. People instinctively feel when a subject is "well-placed" in a frame, but articulating why is surprisingly difficult. The function seeks to formalize that instinct.

## Input

The function accepts a single input: an image. This image is expected to contain at least one cat, and the function evaluates how that cat is positioned relative to the compositional geometry of the frame. The image may be of any resolution, aspect ratio, or style — a casual phone snapshot, a carefully composed portrait, a wide landscape with a cat perched on a distant rock. What matters is not the technical quality of the image but the spatial relationship between the cat and the frame that contains it.

The input image is the entirety of what the function considers. There are no supplementary parameters, no metadata about the photographer's intent, no bounding boxes provided in advance. The function must look at the image as a viewer would — holistically — and determine from the visual information alone whether the cat holds a position of authority.

## Use Cases

The applications of this function span a wide range of contexts where the quality of cat-centric imagery matters.

In content curation and social media, platforms that surface cat photography could use positional authority as a ranking signal. An image where the cat dominates the composition is more likely to feel satisfying and engaging to viewers than one where the cat is an afterthought. Feeding this score into recommendation systems could elevate images that feel purposeful and well-composed.

In photography feedback and education, the function could serve as one dimension of compositional analysis for aspiring photographers. Understanding that a cat scores low on positional authority — even if the photo is well-lit and the cat is adorable — teaches the photographer something concrete about framing and subject placement.

In dataset quality assessment, researchers building computer vision datasets of cats could use the score to filter for images where the cat is prominently and deliberately placed, ensuring training data features cats as true subjects rather than incidental background elements.

In automated photo selection, anyone who has taken fifty photos of their cat and wants to find the "best" one could benefit from a system that evaluates positional authority alongside other qualities. The function helps answer the question: in which of these frames does my cat look like it was meant to be there?

## Three Qualities to Evaluate

The score produced by this function must emerge from the evaluation of three fundamental qualities of the cat's placement within the image. Each quality captures a different dimension of what it means for a position to carry authority.

### 1. Focal Proximity

The first quality is the cat's proximity to the natural focal zones of the image. Every rectangular frame has regions where the human eye is predisposed to land — the geometric center, the intersections defined by the rule of thirds, the points along the golden spiral. These zones are not arbitrary; they are rooted in centuries of artistic practice and in the perceptual habits of human vision. A cat that sits at or near one of these natural focal points inherits the compositional power that the zone carries. A cat placed at the dead center of a frame commands immediate attention. A cat resting precisely at a rule-of-thirds intersection feels aesthetically anchored, as though the grid was drawn around it. Focal proximity does not demand mathematical precision — a cat does not need to be centered to the pixel — but it does ask whether the cat's position coincides with the places in the frame where attention naturally gathers. A cat far from any focal zone, adrift in a compositionally neutral region, lacks this foundational advantage.

### 2. Peripheral Avoidance

The second quality is the degree to which the cat avoids the compositional margins of the frame. The edges and corners of an image are where subjects go to be forgotten. A cat pressed against the left border, cropped by the bottom edge, or nestled into a corner feels accidental — as though it was captured in passing, not placed with intent. Peripheral avoidance measures the cat's distance from these dead zones. This is not simply the inverse of focal proximity; a cat can be away from the edges yet still not near a strong focal point, occupying a kind of compositional no-man's-land. But a cat that is firmly away from the periphery has cleared the first and most essential hurdle of positional authority: it is not marginalized. The margins of a frame carry a specific emotional register — they suggest transience, accident, incompleteness. A cat with positional authority should feel settled and permanent, not like it is about to wander out of the photograph entirely. This quality penalizes placement that reads as careless or incidental, regardless of how the rest of the composition is structured.

### 3. Compositional Gravity

The third and most nuanced quality is compositional gravity — the sense that the cat's position creates a visual center of mass that organizes the image around it. This goes beyond mere location. Compositional gravity is about dominance: does the cat's placement make it feel like the anchor of the frame, the point toward which the viewer's attention is pulled and around which the rest of the image arranges itself? A cat can sit at a strong focal point and still lack gravity if the surrounding composition overwhelms it — if competing elements, open space, or visual noise dilute the cat's hold on the viewer's eye. Conversely, a cat in a slightly unconventional position can radiate extraordinary gravity if the composition funnels attention toward it, if leading lines converge on it, if negative space frames it like a throne. Compositional gravity captures the holistic, almost intuitive judgment that separates a well-placed subject from a commanding one. It is the quality that answers the ultimate question this function asks: does this image feel like it was made for this cat?

## Conclusion

The *cat-positional-authority* function distills a subtle and deeply human judgment into a single number. It asks us to look at a photograph not for what is in it, but for how what is in it has been placed. By evaluating focal proximity, peripheral avoidance, and compositional gravity, the function captures the three pillars of positional authority: being where the eye wants to look, not being where the eye ignores, and commanding the frame with a presence that feels both deliberate and inevitable. The result is a score that respects the complexity of visual composition while remaining grounded in a clear, coherent philosophy — that where a cat sits in a frame is a statement about whether the image belongs to the cat, or the cat merely belongs to the image.