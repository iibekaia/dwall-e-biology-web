# 3D models

Bundled locally, so the topics work offline. Every model is in the public domain or has a free license.

- **candle** — Brass Candleholders by Tina, [Poly Haven](https://polyhaven.com/a/brass_candleholders);
  license [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Modifications: only the holder with one candle was
  kept and split into the parts `holder`, `candle` and `flame`; the crossed flame cards became one card with a transparent
  background; the textures were made smaller.

The living things are under the license [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), unless another license is
given. The Sketchfab models were taken from the
[Objaverse](https://huggingface.co/datasets/allenai/objaverse) archive. Modifications to all of them: turned to face the
viewer, scaled so that their main size is 1 unit, simplified to fewer triangles, metallic shine removed and
textures made smaller (WebP). Further modifications are listed with each model.

- **whale** — [Blue Whale - Textured](https://sketchfab.com/3d-models/blue-whale-textured-d24d19021c724c3a9134eebcb76b0e0f)
  by Bohdan Lvov.
- **human** — [Man Dressed In Suit](https://sketchfab.com/3d-models/man-dressed-in-suit-ae103052b58a450397f42a189aa726b7)
  by 3d-character-br. Only the bones that are needed for walking were kept; teeth and tongue were removed.
- **mouse** — [House Mouse](https://sketchfab.com/3d-models/house-mouse-b2737ba987794081bfb9cebc6aa6b55e) by
  Jean-Christophe Sekinger. The size is measured without the tail.
- **bee** — [Drone bee / Truteń pszczoły](https://sketchfab.com/3d-models/drone-beetruten-pszczoy-7225eb1c47fa4affbc04a0372c9edf3b)
  by Grodzka Gate - NN Theatre Centre.
- **tardigrade** — [Tardigrade - SEM Microphotogrammetry](https://sketchfab.com/3d-models/36b0b9e17f4e413c98af4145ef91b9d6)
  by ijdonnelly11, made from electron microscope photographs.
- **bloodCell** — [DL Beta Challenge C3 Red Blood Cell](https://sketchfab.com/3d-models/dl-beta-challenge-c3-red-blood-cell-714fd0e53baf4976b2d1a2a8ee259b07)
  by Lily. Recoloured red.
- **bacterium** — [Procariote Cell](https://sketchfab.com/3d-models/procariote-cell-3340db5368844569a33adb5920d004c4) by
  anggelomos. The flagellum was shortened to a third; the size is measured without it.
- **virus** — [Influenza Virion (PathogenAR)](https://3d.nih.gov/entries/3DPX-013373) by kbrowne, NIH 3D (NIAID).
- **dna** — [B-DNA ribbon (backbone) + sticks (bases)](https://sketchfab.com/3d-models/84919dbce27b46309e71e75ad9c64c90)
  by gvsuchem, from the Protein Data Bank entry 1K8J. Cropped to a piece as tall as it is wide.
- **oak** — [Oak tree](https://sketchfab.com/3d-models/oak-tree-6468dd4d3eb240ef902b9057d9913606) by evolveduk.
- **mushroom** — [Fly Agaric Mushroom](https://sketchfab.com/3d-models/fly-agaric-mushroom-d6c3876f091b4de49a38553a177bab0f)
  by Timothy Hsu.
- **trout** — [Rainbow Trout](https://sketchfab.com/3d-models/rainbow-trout-a3c84afcb0324e9c9cac63697e066229) by GentryHS
  EAST (Alex Vang).
- **lizard** — [Japanese Grass Lizard](https://sketchfab.com/3d-models/cc0-japanese-grass-lizard-8ec4811184f34fc5b6699eca34008f68)
  by ffish.asia / floraZia.com, a scan of a real animal; license
  [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The long tail was curled, and the photographs on the surface
  became colours of its points.
- **pigeon** — [Pigeon 3](https://sketchfab.com/3d-models/pigeon-3-4383b3f88d9646c7b2f336266eaad947) by tomkranis.
- **bat** — [Bat flying](https://sketchfab.com/3d-models/bat-flying-de028c94ae87414e9da27b294afa97ac) by rafaelrafi. One
  moment of its flight, without the skeleton.
- **dolphin** — [Bottlenose Dolphin](https://sketchfab.com/3d-models/bottlenose-dolphin-4bb04fa58d6846938e07bb38507e3f3a)
  by popcornbag. The skeleton was removed.
- **heart** — [human heart](https://sketchfab.com/3d-models/human-heart-bc51630b88b94f5fb6bdaef1488041c3) by sammite.
- **vessels** — [Angiology](https://sketchfab.com/3d-models/angiology-0caae8f894cc40b69f3f78adf14b9665) by Z-Anatomy, based
  on BodyParts3D; license [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), which also covers the modified
  file here. Only the arteries and the veins were kept; they were made a little thicker and recoloured.

The human egg cell is not a file: `eggCellModel` in `src/app/scene-objects/life-models.ts` builds it. The heart
muscle cells are built by `levels-of-life/muscle-cells.ts`: no free realistic model of one was found.
