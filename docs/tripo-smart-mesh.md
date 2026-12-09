# Making assets with Tripo Smart Mesh — optional notes for agents

This is a record of how the assets in the organizer's sample video were made: an agent operated Tripo Studio in a browser. It is optional. Assets can be made in any way.

Whether to use Tripo at all, which assets to make and how many, which settings to use, and how many credits to spend are the creator's decisions. Tripo operations consume the creator's credits, so these are things to settle with the creator rather than assume.

Screen labels below are from the English UI as of November 2026. They can differ by display language and change over time.

## What it needs

- A browser signed in to Tripo Studio, with credits available
- An agent that can operate that browser

## Flow

1. **Generate an image** on the image page (`/workspace/generate-image`).
2. **Turn it into a Smart Mesh.** Opening an image's preview shows "Generate Smart Mesh". The Topology panel has Quad or Triangle and a Polycount from 500 to 25,000.
3. **Texture it.** The model's page has a "Texture" button, which textures the mesh from the source image.
4. **Export it.** "Export" offers a format and a texture resolution. The file arrives in the browser's download location, named `tripo_convert_<id>.glb` for GLB regardless of the file name entered.
5. **Import it into the scene.** The sample's GLB files had their front toward -Y in Blender. Their sizes are not normalized, so each was scaled by height.

## What the sample used

For reference only. None of this is a recommendation.

- Image: GPT Image 2.5, aspect 1:1, four candidates per prompt, one picked
- Smart Mesh: AI model P2.0, Quad, Polycount 25,000 for the tree and houses, 12,000–15,000 for small props
- Export: GLB, texture resolution 4k (3–7 MB per file)

## Prompts

The sample's image prompts had two parts that do different jobs.

**Form that helps image-to-3D.** One object per image, the whole object visible and centred, a three-quarter view, a plain white background, no ground, no other objects, no text. This part is useful whatever the style is.

**Style.** The sample asked for a flat cel-shaded look, because its shading was done in the scene. That is the sample's taste. The style part is where the creator's own world goes.

The sample's prompt ending, as a record of both parts together:

```
Stylized cel-shaded anime background art style: flat solid colors, no gradients, no texture noise, crisp clean shapes, minimal shading, thin dark outlines. Even neutral daylight, no cast shadows. Three-quarter front view from slightly above, the whole object fully visible and centered, plain flat pure white background, no ground, no other objects, no people, no readable text, no logo.
```

The sample's subject description for the tree:

```
A single isolated decorated Christmas tree game asset, about twice the height of a person. A plump full fir tree with clearly layered branches, white snow resting on the branch tips, red and gold bauble ornaments, a golden bead garland spiralling around it, a large golden five-pointed star on the top, a short brown trunk standing in a round wooden tub wrapped with a red ribbon.
```

## Observations from the sample run

- Polycount went back to 5,000 each time a new model was set up.
- After pressing "Export", the file sometimes took about 20 seconds to arrive.
- While a new row of images was still generating, "Generate Smart Mesh" in the preview sent the image one row off. Reloading the page first avoided it.
