# Invitation image slots

Drop optional images in this folder. Every slot is optional: when a file is
missing the invitation draws its own procedural art instead, so nothing breaks.
No code change is needed. Rebuild the app after adding files.

File names are fixed. Use any one of `.webp` (preferred), `.jpg`, `.jpeg` or
`.png`. If two exist, the order tried is webp, jpg, jpeg, png.

| File name (no extension) | Where it shows | Size (px) | Aspect ratio | Budget |
| --- | --- | --- | --- | --- |
| `cover_bg` | Cover scene behind the palace doors | 1080 x 1620 | 2:3 portrait (9:16 also works) | 250 KB |
| `hero_bg` | Hero backdrop behind the arch portrait | 1600 x 900 | 16:9 | 250 KB |
| `section_bg_1` | Background of 1st, 4th, 7th... sections | 1200 x 1200 | 1:1, seamless tile or soft texture | 150 KB |
| `section_bg_2` | Background of 2nd, 5th, 8th... sections | 1200 x 1200 | 1:1 | 150 KB |
| `section_bg_3` | Background of 3rd, 6th, 9th... sections | 1200 x 1200 | 1:1 | 150 KB |
| `couple_portrait` | Arch portrait in the hero (replaces the drawn couple) | 900 x 1200 | 3:4 portrait, arch crop | 200 KB |
| `story_1` .. `story_4` | The four story chapters | 800 x 920 | about 6:7 | 120 KB each |
| `gallery_1` .. `gallery_6` | The six gallery tiles | 1200 x 1500 | 4:5 portrait | 180 KB each |

Total budget for everything: about 2 MB. Keep each file under its budget.
Export WebP at quality 75 to 80.

Notes

- Section backgrounds sit under a 80 to 90 percent scrim, so keep them soft and low contrast.
- `cover_bg` is shown with the palace doors, seal and elephants painted on top. Keep the centre clear for the doors.
- `story_n` and `gallery_n` can also be set per item in `invite_config.dart` with `asset: 'assets/...'`; an explicit path wins over the slot.
- `couple_portrait` can be overridden by `couplePhotoAsset` in `invite_config.dart`.
- Slot names can be changed through `InviteImageSlots` in `invite_config.dart`.

Link preview (OG) image

The social preview image is not an asset slot. Replace `web/invite-og.png`
(1200 x 630, 40 KB to 300 KB, PNG or JPG) and rebuild the web app.

Prompts for generating these images: `docs/INVITE_IMAGE_PROMPTS.md`.
