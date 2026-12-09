# Christmas OC Relay — production brief for agents

This folder is the production kit for "Christmas OC Relay" (クリスマス オリキャラ リレー), a creative event. The person you are working with (the creator) is making one short clip for it.

This file tells you what the event asks for and what is in this folder, so the creator does not have to explain it to you. It is a description, not a procedure. How the clip gets made is up to the creator and you.

`README.md` and `layout_guide.png` are the human-facing versions of the same information, in Japanese. The event overview, how to enter, submission and usage terms are on the event page, not in this folder.

## What is being made

A short vertical video of the creator's own original character dancing in a Christmas scene. The organizer cuts all entries together into one relay video, with hard cuts or dissolves between them.

## Output format

- 1080×1920 (9:16 vertical)
- 30 fps
- 500 frames (about 16.7 seconds)

## What stays aligned

The spatial relationship between the camera, the character and the tree stays fixed as far as possible. Roughly matching is enough.

- **Character**: stands around the centre of the frame, facing the front-left of the frame, dancing.
- **Tree**: a Christmas tree directly behind the character, at about the same size as the template's placeholder. Differences in size that come from the design are fine. The character and the tree are the subject. Everything else is background.
- **Camera**: low, looking up. Handheld-style shake is fine. Changing the distance or tilting the camera is not.
- **Dance**: the distributed motion (`dance_motion.vrma`). A creator who wants to may remake it with their own flavour, as long as it stays a similar dance.
- **Music**: the shared track.

Breaking these on purpose is welcome. A tree that drops in from above is fine. If the layout reads roughly the same when the clips are lined up, the entry connects with the others.

## What is free

- The character (the creator's own)
- The tree's shape, decoration and colour
- The whole background: place, buildings, ground, sky, props
- Colour and lighting mood, and effects such as snow or lights

## What the creator decides

Tools, renderer, art style, which assets to make and how many, and any use of paid services or credits are the creator's decisions. The template happens to be a Blender file set to EEVEE; that describes the file, not a requirement.

## Files

| File | What it is |
| --- | --- |
| `README.md` | Human-facing summary (Japanese) |
| `CLAUDE.md` | A one-line pointer that makes Claude Code load this file |
| `layout_guide.png` | Layout diagram for humans: camera view, top view, side view, what is aligned and what is free |
| `template_scene.blend` | Template scene, a placeholder blockout |
| `dance_motion.vrma` | The distributed motion |
| `music_Sleigh_Bells_and_Bounce.mp3` | The shared music (1 min 53 s) |
| `sample_video.mp4` | One finished entry made by the organizer (1080×1920, 30 fps, 16.7 s, with audio) |
| `docs/tripo-smart-mesh.md` | Optional notes on how the sample's assets were made with Tripo Smart Mesh |

## template_scene.blend

A placeholder blockout. The character, the tree and the background are simple shapes that mark positions, and all of them are meant to be replaced. Colours only identify roles: orange is the character, green is the tree, blue is the background.

- Saved from Blender 5.2, render engine EEVEE, 1080×1920, 30 fps, frames 1–500.
- Axes: the character's front is -Y, up is Z, units are metres. The camera sits on the -Y side and looks toward +Y.

### Collections

| Collection | Contents | Role |
| --- | --- | --- |
| `01_CHARACTER_fixed_position` | `Placeholder_Character`: a humanoid armature with rigid primitive parts parented to its bones, dancing the distributed motion | Position and facing are aligned. The character itself is replaced |
| `02_CAMERA_fixed` | `TemplateCamera` | Aligned |
| `03_TREE_fixed_position` | `Placeholder_Tree`: stacked cones with a star | Position and rough size are aligned. The tree itself is replaced |
| `04_BACKGROUND_free` | Box houses, lamp posts, small trees, a ground plane | Free. Only an example of where background could go |
| `05_LIGHT_free` | One sun light | Free |
| `99_GUIDE_not_rendered` | A ring and facing arrow at the character's spot, a ring at the tree's spot. Hidden from render | Reference |

### Numbers

| | Value |
| --- | --- |
| Character | Location (0, 0, 0). Rotated -35° about Z, so it faces 35° toward screen-left from facing the camera. The placeholder is about 1.7 m tall |
| Camera | Location (0, -2.718, 0.544). Pitched 11.7° above horizontal (rotation X 101.7°), no roll. Focal length 30.4 mm, sensor 36 mm with sensor fit Auto, so 36 mm applies to the vertical side. No depth of field, no shake |
| Tree | Location (0, 1.9, 0), 1.9 m directly behind the character. The placeholder is about 4.0 m tall including the star and about 2.6 m wide |
| Music | A sound strip in the sequencer, starting at frame -534, so frame 1 falls about 17.8 s into the track. The path is relative to the .blend |

### How the dance is set up

- The placeholder's armature is the standard humanoid from VRM Add-on for Blender (VRM 1.0). The motion was applied with the add-on's VRM Animation import.
- The action `Dance_Motion` is a 64-frame loop (frames 1–65, the last pose equals the first). It sits on an NLA strip with scale 0.94 and repeats to cover the frame range. That makes one loop about 60 frames (about 2 s) and one beat about 15 frames, which matches the music.

## dance_motion.vrma

A VRM Animation file. It holds body and finger rotations and the hips translation. It has no facial expressions.

- One loop is about 2.0 seconds, and the last pose equals the first.
- It is already retimed to the music (×0.94 of the original 64-frame loop at 30 fps), so applied as is it runs at the same speed as the template.
- It applies to VRM 1.0 humanoids. For characters in other formats, how to bring the motion over is the creator's call.

## sample_video.mp4

One finished entry by the organizer, included for reference. Its scene data is not in this folder. It shows one interpretation and is not a target style.
