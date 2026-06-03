# cohen_vedio.skill

A reusable skill for turning chapter-based fiction into a complete comic episode production package.

The project workflow is now centered on chapter-by-chapter comic creation.
Before execution, ask whether the user wants to generate a comic, a comic video, or both. The default is to generate both the comic and the comic video; if the user explicitly chooses comic-only, generate only the comic.

1. write one video-picture text description for each chapter
2. call `img-gen` from those descriptions to generate several key images per chapter
3. insert extra bridging images between generated images so the comic reads continuously
4. add matching Chinese narration/caption text to every image
5. assemble the ordered images and captions into one complete comic episode
6. turn the comic episode into a 2–8 minute video by splitting it into one-minute HyperFrame subvideos and merging them

Main instructions are in `SKILL.md`.
