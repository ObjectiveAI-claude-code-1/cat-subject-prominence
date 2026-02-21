# cat-subject-prominence

Evaluates the subject prominence of a cat in a photograph — how powerfully the cat registers as the visual subject when a viewer first encounters the image.

This function does not judge artistic merit, emotional impact, or photographic quality. It measures one thing: how much does the cat own this image?

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|---|---|---|---|
| `photograph` | image | Yes | A photograph containing at least one cat. |

The photograph can be any format — a staged portrait, a candid phone snapshot, a wide-angle scene, or anything in between. The function assumes the cat is present and evaluates how much the composition elevates or diminishes it.

## Output

A scalar score from **0.0** to **1.0**:

- **Near 1.0** — The cat fills or dominates the frame, commanding immediate attention through its size, position, and visual isolation. A close-up portrait of a cat's face is the upper extreme.
- **Near 0.5** — The cat is visible and noticeable but shares the frame with its environment in a balanced way. It neither dominates nor disappears.
- **Near 0.0** — The cat is small, peripheral, or lost within a much larger scene. The viewer must search the image to find it. A wide landscape with a distant cat is the lower extreme.

## What It Evaluates

The score is derived from three distinct qualities, each evaluated independently and combined into the final result.

### 1. Scale

How much of the image's total area does the cat occupy? This is the most fundamental dimension of prominence — pure relative size. A cat whose body or face fills most of the frame is impossible to miss. A cat that occupies only a sliver of the image is easy to overlook entirely.

Scale does not consider where the cat is positioned or what surrounds it. It answers one question: if you drew a boundary around the cat, what fraction of the photograph would that region account for?

- **High scale:** A tight portrait where the cat stretches from edge to edge.
- **Low scale:** A wide scene where the cat is a small shape among many elements.

### 2. Placement

Where does the cat sit within the frame's geometry? Not all positions carry equal visual weight. A cat centered in the image, or positioned along natural sight lines, commands more attention than a cat pushed into a far corner or cropped at the edge.

Placement acknowledges that a modestly sized cat can still carry meaningful prominence if it occupies the right position — at the intersection of leading lines, framed by negative space, or anchored at the compositional center of gravity.

- **Strong placement:** The cat sits where the viewer's eye naturally lands first.
- **Weak placement:** The cat is tucked into a peripheral location the eye tends to skip over.

### 3. Compositional Dominance

What is the relationship between the cat and everything else in the scene? Even a large, well-placed cat can be overshadowed if the surrounding environment is visually overwhelming. Cluttered rooms, bright competing objects, and busy patterns fragment attention and pull it away from the cat.

Compositional dominance asks whether the scene defers to the cat or competes with it — whether the cat feels like the reason the photograph exists, or merely one element among many.

- **High dominance:** A clean, simple background that lets the cat emerge as the undisputed focal point.
- **Low dominance:** A busy, cluttered environment where multiple elements fight for the viewer's attention.

## Use Cases

- **Photo curation:** Sort and filter cat photography collections by how prominently the cat appears. High-prominence images make strong profile pictures, thumbnails, and hero images; lower-prominence images work as atmospheric or contextual shots.
- **Adoption websites:** Automatically select the best representative photo of a cat — one that actually showcases the animal rather than the environment around it.
- **Editorial layout:** Decide which images deserve full-page treatment versus smaller supporting placements based on how strongly the cat reads as the subject.
- **Social media:** Identify which photos will perform best as posts or cover images, where the cat needs to register immediately at small sizes and during fast scrolling.
- **ML training data:** Filter for high-prominence images to improve training data quality for cat recognition or breed classification pipelines, ensuring the subject is clearly visible in each sample.

## Scoring Philosophy

The three qualities work together as layers. Scale establishes the baseline — a cat cannot be prominent if it is barely visible. Placement refines the assessment — position within the frame can elevate or undercut the impact of size. Compositional dominance provides the final context — the relationship between the cat and its environment determines whether size and position translate into genuine visual command.

A photograph where all three qualities score highly represents maximum prominence. A photograph where all three score poorly represents the opposite. Most images fall somewhere in between, and the interplay of these three qualities produces a nuanced score rather than a crude measure of size alone.