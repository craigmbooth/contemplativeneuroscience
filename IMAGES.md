# Image Style Guide

How the artwork on each site looks, and how to write Midjourney prompts that match it. When asked for a Midjourney prompt, read the section for the site in question, use the prompt recipe below, and check the result against the "Avoid" list.

This covers the generated artwork: theme paintings, the home-page banner and the logo. Figures inside posts are charts drawn from a paper's numbers or adapted from its figures (see `STYLE.md`), never generated images.

## Where Images Appear, and What That Demands

| Image | File | Size | Shown as |
|---|---|---|---|
| Theme painting | `sites/<name>/public/assets/images/themes/<theme_key>.webp` | 800×800, WebP q80 | 180–250px beside the theme page's heading; the left panel of every share card for the theme and its posts |
| Theme thumbnail | `…/themes/thumbs/<theme_key>.webp` | 240×240, WebP q80 | Home page and Research Themes question cards |
| Home banner | `sites/<name>/public/assets/images/index_header.jpg` | 2048×835, progressive JPEG q78 | Full-width banner, with the site title in large white text across the middle and the round logo overlapping its bottom edge |
| Logo | `…/images/logo_sm.png` (400×400), `logo-96.png`, `logo.png`, favicons | square PNG | Round avatar under the banner, in the slim top bar at 36px, on share cards at 44px |

These sizes put constraints on the art:

- **It has to read at thumbnail size.** At 240px, and on a phone even smaller, only one strong shape and one area of light survive. Fine detail is lost.
- **The share card crops the sides.** The share card takes a 500×630 portrait slice from the middle of the square painting, dropping about 10% at each side. Keep the focal point in the central two-thirds.
- **It has to work as a set.** Theme cards sit in a grid of 3–4 per row, so each painting should differ in subject but share medium, darkness and palette logic.
- **The banner must leave room for the title.** The middle of the banner sits behind large white text and the bottom centre behind the logo. Both areas need to be dark and calm.

Missing paintings fall back to `default-theme.webp`, a flat grey placeholder. It's not a style example.

### Preparing a Generated Image

1. Generate square (`--ar 1:1`) and upscale.
2. If the image came back with strips of bare paper or a border at its edges, crop them off (keeping it square) before resizing; sharp's `extract({ left, top, width, height })` does it.
3. Save the painting as an 800×800 WebP at quality 80, and a 240×240 thumbnail with the same name in `thumbs/`. From the repo root, with the project's own sharp:
   ```bash
   node -e "const s=require('sharp'); const [i,k]=process.argv.slice(1); s(i).resize(800,800).webp({quality:80}).toFile('sites/contemplative/public/assets/images/themes/'+k+'.webp'); s(i).resize(240,240).webp({quality:80}).toFile('sites/contemplative/public/assets/images/themes/thumbs/'+k+'.webp')" input.png <theme_key>
   ```
4. Set `image_format: webp` in the theme's front matter, then build: the share cards regenerate from the new painting.

## Contemplative Neuroscience

### The Visual Language

**Medium: a textured oil painting on canvas.** Visible brushwork, with thick palette-knife impasto in the light areas, thin scumbled and dry-brushed darks, canvas weave showing through, and sometimes vertical scratches or drips in the ground. It should look like a photograph of a real painting, never a digital render.

**Subject: one natural phenomenon standing in for the theme.** Water (a wave, ripples, a still sea), sky (cloud, mist, storm light), fire and embers, a shaft of light, dust or sparks, ice, a nebula or galaxy, a tree. The metaphor is direct but never literal. Craving is a wave whose crest is on fire; emotion is ripples spreading from one drop; the self is a soft cloud of light in darkness. There are no people, faces, hands, meditators, Buddhas, lotuses, brains, neurons drawn as diagrams, symbols or text.

**Composition: one focal point near the centre, surrounded by space.** A single area of light (a glow, a flare, a bright crack) sits roughly in the middle against a large, quiet field. Horizons, when there are any, sit low. No borders or frames. The edges fade into darkness or texture.

**Light and palette: a dark ground with one luminous accent.** Most paintings are low-key. The ground is near-black, deep navy, slate teal or charcoal (measured backgrounds are about #0e2227–#1a1b19). One warm or cool light breaks through it:
- ember orange and coral (#e69870, #bd775a, #b9725c) for heat, desire, the body;
- amber and old gold (#e0a45c, #bd956f, #ddca9f) for time, attention, sleep;
- silver, pearl and pale blue (#a6b7bb, #bbb6c2, #c5cadc, #82a8c5) for fragility, fading, the self, pain.

Two themes are deliberately high-key: compassion (warm peach and lavender clouds against a soft aqua sky) and deep states (a pale pearl sea, almost white). Use light for themes about warmth, openness or stillness; otherwise stay dark.

**Mood: quiet, contemplative and a little mysterious.** Like a nocturne, or the moment just before or after something happens. Not cheerful, not dramatic horror, not sci-fi. The historical touchstones are tonalist nocturnes (Whistler), Turner's late light and sea paintings, and contemporary atmospheric abstract painting.

### Avoid

Photorealism; glossy 3D or digital-art rendering; neon, cyberpunk or sci-fi glow; fantasy illustration; saturated rainbow colour; busy scenes or several focal points; symmetry like a logo; anything literal (brains, people meditating, lotus flowers, chakras, temples); text, letters or watermarks; vignettes and frames.

### The Theme Paintings

| Theme (`theme_key`) | Subject | Palette | What it stands for |
|---|---|---|---|
| Adverse effects (`adverse-effects`) | A sheet of ice or glass seen from above, fractures radiating from a bright point of impact | Slate teal ground, pale cyan-white cracks | Fragility, something giving way |
| Aging (`aging`) | Concentric rings swirling inward like tree rings or a vortex, with a warm glow at the centre | Charcoal, a faint gold rim, amber core | Time accumulating |
| Biological health (`biological-health`) | A tree whose branches are glowing red-orange veins, brightest at the trunk | Green-black ground, ember orange | The body's branching networks |
| Brain structure (`brain-structure`) | Dark folded ridges filling the frame, like cortical folds or mountains from the air | Near-monochrome charcoal and blue-grey | Physical structure, folds |
| Compassion (`compassion`) | Billowing clouds lit warmly from one side, with flecks of gold, in thick impasto | Peach, pink and lavender on soft aqua (light) | Warmth, openness |
| Craving (`craving`) | A wave breaking on a dark sea, its crest on fire, sparks in the air | Deep teal night, flame orange | Desire as heat that rises and breaks |
| Death (`death`) | A faint glow of silvery mist dissolving into a black void | Black, pale silver-violet | Fading, the unknown |
| Deep states (`deep-states`) | A calm, luminous sea stretching to a hazy horizon, the sun diffused | Pearl, cream and silver (light, near-monochrome) | Stillness, absorption |
| Emotion (`emotion`) | Concentric ripples spreading across dark water from one drop, glowing orange at the centre; canvas texture visible | Navy, ember orange | Feeling spreading outward from a cause |
| Immunity (`immunity`) | A soft-focus cluster of glowing spheres, some coral-red, some teal | Near-black, coral and teal | Cells, defence |
| Mental health (`mental-health`) | Coral-pink light breaking through dark blue storm cloud and mist | Navy and grey-blue, rose light | Light returning after a storm |
| Focus and mind wandering (`mind-wandering`) | A single vertical shaft of golden light falling through darkness, gold dust drifting and scattering at its base | Umber-black, amber gold | Attention held, and drifting away |
| Brain waves (`brain-waves`) | A calm sea at dusk seen from low down, rows of silver-white crests catching a faint pink light near a misty horizon | Navy to slate blue, silver, a touch of rose | Rhythm: regular waves, made visible |
| Brain networks (`brain-networks`) | A starling murmuration: a scatter of tiny dark specks swirling out of a soft rose-pink glow, on a smooth gradient from near-black navy to pale periwinkle | Navy, periwinkle, rose | Many parts moving as one |
| Brain responses (`brain-responses`) | A burst of pale blue-white light and spray sweeping up from a low dark horizon, with a small amber-gold glow at its base | Dark teal-navy, ice blue, amber | A reaction rising from one point |
| Pain (`pain`) | A sharp red flare, like a crack of lightning, meeting billowing blue-white spray in the dark | Charcoal and steel blue, one red accent | A sudden sharp signal against calm |
| Self (`self`) | A soft cloud of blue-white light, like a nebula, centred in deep navy darkness | Navy, silver-blue | A self without hard edges |
| Sleep (`sleep`) | **Made:** a cream crescent moon sinking into rolling bands of teal and deep navy under a starry teal sky, a small closed eye drawn beside it (a cream border was cropped off) | Night blue, teal, warm gold (the most saturated) | Night, drifting off |

The retired Brain theme's painting (`neurological-correlates.webp`, gold particles glittering through a pale gold-green haze on a dark, scratched ground) stays in `public/` so its old URL keeps working, but no theme uses it.

The three brain topics (2026) are smoother than the earlier paintings, with soft gradients and thick paint only at the focal point; that's a good model for new paintings too.

When adding a theme, choose a natural phenomenon not already used above, and a palette that sits beside its neighbours in its group on the home page (`site.themeGroups`) without repeating them.

### The Home Banner

A wide deep-space nebula: violet and lavender clouds on the left and centre, fading to slate green-grey at the right, with a fine star field. Unlike the paintings, it's photographic and digital. It's dark enough everywhere for white text, with no bright stars or focal points behind the title.

### The Logo

A head in profile, facing right, as a silhouette filled with galaxy and nebula imagery (deep navy, teal and violet, with stars), with a white spiral curving out from the centre of the head. The style is a flat-silhouette double exposure, on a white background.

### Prompt Recipe

Build the prompt in this order: **medium, subject (the metaphor), light, palette, composition, texture, mood**, then the parameters. Name one subject and one light source. Spell out the palette in plain colour words. Keep the prompt to one or two sentences; Midjourney weights the first words most.

```
textured oil painting on canvas, <one natural phenomenon as the metaphor>, <the single light source and where it falls>,
<ground colour> with <accent colour>, single focal point in the centre, large dark negative space, visible brushstrokes
and palette-knife impasto, canvas texture, quiet contemplative atmosphere, tonalist nocturne
--ar 1:1 --no people, faces, figures, text, letters, watermark, frame, border, 3d render, photograph, neon
```

For consistency with the existing set, give Midjourney two or three of the existing paintings as **style references** (`--sref` with their image URLs, for example `https://contemplativeneuroscience.com/assets/images/themes/emotion.webp`, or the images uploaded to Midjourney). Use a moderate style weight (`--sw`) so the reference sets the medium and palette without copying the subject. Pick references whose palette suits the new theme: warm (`craving`, `emotion`, `mind-wandering`), cool (`self`, `adverse-effects`, `pain`) or light (`compassion`, `deep-states`). Parameter names change between Midjourney versions, so check them against Midjourney's current documentation.

Generate several variations and choose the one that still reads at 240px, keeps its focal point inside the middle two-thirds, and looks like a painting rather than a render.

**Example: a new "Attention" theme**

```
textured oil painting on canvas, a single candle flame burning perfectly still in a dark room, a thin thread of smoke
rising straight up, warm amber light falling off quickly into darkness, umber-black ground with amber gold,
single focal point in the centre, large dark negative space, visible brushstrokes and palette-knife impasto, canvas
texture, quiet contemplative atmosphere, tonalist nocturne
--ar 1:1 --sref <emotion.webp URL> <mind-wandering.webp URL> --sw 200 --no people, faces, figures, text, letters,
watermark, frame, border, 3d render, photograph, neon
```

**Example: regenerating the Emotion painting**

```
textured oil painting on canvas, concentric ripples spreading across still dark water from a single falling drop,
the centre of the ripples glowing ember orange as if lit from below, deep navy ground, single focal point in the
centre, large dark negative space, thick paint on the ripple crests, canvas weave visible in the dark water, quiet
contemplative atmosphere
--ar 1:1 --no people, text, frame, border, 3d render, photograph
```

**For a banner**, use `--ar 5:2` (then crop to 2048×835), ask for "deep space nebula, violet and lavender clouds fading to slate green, fine star field, photographic", and add "dark and even across the centre, no bright stars in the middle" so the title stays readable.

## Training Evidence

*Draft direction, from five reference covers the site owner liked (cover art in the Waking Up meditation app). The style is mid-century modern abstraction. Describe it in prompts with the words below; never use another product's covers as style references or recreate a specific cover. Every theme, the home banner and the logo have their final images.*

### What the References Have in Common

**A 1960s abstract print.** Each cover looks like a mid-century modern work on paper. It might be a screen print, a hard-edge painting, a cut-paper collage or a Swiss-style poster. It's flat, graphic and handmade, not painterly like the sister site's oils, and never glossy or digital.

**One bold geometric motif, centred.** Each cover is built from simple shapes: discs, rings, arcs, quarter-circles, half-moons, triangles, spirals and parallel bands. Usually one large form (a sun-like disc, a set of concentric rings, a spiral of quarter-circles, a triangle under a blob) sits in the middle with open space around it. The composition is often symmetric or split in two, for example light above and dark below, or a flat half and an engraved half.

**The human figure reduced to geometry.** A head in profile repeated in staggered layers like a motion echo, a bust broken into segments, a rounded blob with a circle for a head. People appear, but only as shapes and silhouettes, never faces with features.

**Collage with vintage scientific imagery.** Flat colour shapes are combined with one old printed element: a 19th-century engraving (a nautilus shell), a technical drawing (fine ruled lines ending in small circles, a contour or flow diagram), or a muted photograph (layered blue mountain ridges). This makes the covers feel both intellectual and handmade.

**Printed, aged texture.** Cream or aged beige paper, fine grain, speckles and dust, slightly worn ink, occasional misregistration. Gradients are rare, and soft and grainy when they appear. One reference uses smooth retro rainbow gradients converging on a point, like a 1970s prism.

**Colour: a restricted, warm, earthy print palette.** Typically three to five inks plus the paper:

- **Grounds:** warm cream and off-white (about #f6efe2), aged parchment and beige (#e8dcc6), or charcoal-black (#22201d) and deep navy (#141a2e).
- **Warm inks:** vermilion and tomato red (#d9442b), deep crimson (#a3141e), brick and rust (#9b4a2c), burnt orange (#e0702f), mustard and ochre (#e2b04a), golden yellow (#f2b43c).
- **Cool and earthy inks:** slate and Prussian blue (#3f6d8c), teal (#1f7a7a), dusty blue-grey (#9fb3c2), olive green (#8b9a5b).
- **How they're combined:** warm reds and ochres against one cool blue or teal, with large areas of cream or black. The colours are fully saturated but slightly muted by the paper, as if printed rather than lit.

### Palette for Training Evidence

Keep the references' warm print palette, and let the site's sky blue (#0ea5e9, which also appears as a softer #7dd3fc or #38bdf8 in prints) be the recurring cool ink, so every cover ties back to the brand. Ground on cream paper or deep navy (#082f49, the site's top bar). A typical set: cream ground, vermilion, mustard, sky blue, navy. Vary which warm ink leads from theme to theme, so the home-page grid reads as a set and not a repeat.

### Subjects: Exercise as Geometry

Abstract the sport into the shapes the references already use. Combine one flat geometric motif with at most one vintage collage element.

Keep the collage element free of notation: engravings of objects, concentric rings, ruled guide lines and contour lines work; molecule diagrams, chemical structures and labelled technical drawings don't, because Midjourney fills them with chemical symbols and lettering. For supplements especially, suggest the substance with shapes (dots, crystals, a scoop), not chemistry.

Themes are grouped: four parents (Strength, Cardio, Supplements, Recovery), each with sub-themes, plus Fat Loss (a parent with three topics) (`site.themeGroups` in `sites/training/site.ts`). A sub-theme's image should look related to its parent's, for example sharing the parent's leading ink: vermilion for Strength and its topics, mustard for Supplements and its topics, sky blue for Cardio and its topics, teal for Recovery and its topics, burnt orange for Fat Loss.

| Theme (`theme_key`) | Motif ideas | Collage element ideas |
|---|---|---|
| Strength Training (`strength`), parent | **Made:** a barbell end-on as two stacked rings (vermilion, mustard, navy) with a small sky blue disc on top, balanced on a vermilion triangle, with a faint lever-and-fulcrum line drawing | A fine technical drawing of a lever and fulcrum; a 19th-century anatomical engraving of an arm |
| Muscle Hypertrophy (`hypertrophy`), under Strength | **Made:** a wave of fine vermilion fibre lines curling into a half-moon over a navy hill, a small sky blue disc in its curl | A faint engraving of muscle fibres, cropped into a circle |
| Training Volume and Frequency (`training-volume`), under Strength | **Made:** two towers of vermilion and mustard plates, one taller, on a slate blue ground (cropped from the original to remove cream strips at the sides) | A small engraving of a metronome |
| Load and Effort (`load-and-effort`), under Strength | **Made:** a large navy disc pressing down on a vermilion arch over pale blue, on a mustard triangle | An engraved coiled spring, squeezed between the disc and the triangle |
| Strength Training and Health (`strength-and-health`), under Strength | **Made:** a tall vermilion bone-like column in front of a sky blue sun disc, standing on a navy half-moon on a thin horizon line | None: the flat shapes alone worked |
| Cardio (`cardio`), parent | **Made:** a running figure repeated six times in overlapping layers from teal through navy to burnt orange, in front of a large sky blue sun, with a faint chronophotography strip behind | A Victorian chronophotography sequence of a runner; a faint heart-rate trace in fine ruled line |
| Interval Training (`intervals`), under Cardio | **Made:** alternating tall and short sky blue and mustard bars rising and falling over a half-set sky blue sun, on a navy base with a faint trace line | A stopwatch dial engraving; a fine ruled chart of alternating peaks |
| Fitness and Longevity (`fitness-and-longevity`), under Cardio | **Made:** sky blue and navy stripes running to a low vermilion sun on the horizon, a faint hourglass in the sky | A faint unlabeled engraving of an hourglass |
| Lifting and Cardio Together (`lifting-and-cardio`), under Cardio | **Made:** two interlocking rings, vermilion and sky blue, overprinting to deep violet where they cross | A faint fine-line engraving of a pair of gears meshing |
| Supplements (`supplements`), parent | **Made:** a scoop seen from above as a large mustard disc holding a heap of sky blue and vermilion dots, with a navy handle. Leading ink: mustard | Concentric measuring rings and ruled guide lines, like an old engineering blueprint |
| Creatine (`creatine`), under Supplements | **Made:** a stepped pyramid of mustard and ochre blocks, shading to navy on one side, under a large sky blue disc | A 19th-century mineralogy engraving of a single quartz crystal |
| Protein (`protein`), under Supplements | **Made:** a stack of bowls and discs (mustard, orange, sky blue, cream, navy) with a wheat sheaf standing through them | A faint 19th-century engraving of a wheat sheaf |
| Caffeine (`caffeine`), under Supplements | **Made:** a mustard bowl with a navy ribbon rising into orange and blue steam beside a fine coffee-plant engraving | A faint unlabeled engraving of a coffee plant branch |
| Recovery (`recovery`), parent of Cold and Heat | **Made:** a pale half-moon setting into a deep teal bowl of nested arcs, with a fine line of a reclining figure inside (a white border was cropped off) | A faint engraving of a resting figure's outline reduced to a single curved line |
| Cold and Heat (`cold-and-heat`), under Recovery | **Made:** a disc split down the middle, teal with fine ripple lines on the left and vermilion with wavy heat lines on the right | A faint unlabeled engraving of a thermometer |
| Sleep (`sleep`), under Recovery | A crescent moon resting over slow teal and deep navy wave bands, with a few small cream star dots | A faint engraving of a closed eye reduced to a single curved line with lashes |
| Fat Loss (`fat-loss`), parent of Exercise Versus Diet, Keeping Muscle While Dieting, and Appetite and Compensation | **Made:** a large vermilion sun followed by three shrinking orange discs along a navy horizon, with a small engraved balance scale at the left | A faint unlabeled engraving of an old balance scale |
| Exercise Versus Diet (`exercise-vs-diet`), under Fat Loss | **Made:** a vermilion disc and a mustard disc side by side on a navy beam balanced on a navy triangle, on cream | A faint engraving of a pair of old weighing pans |
| Keeping Muscle While Dieting (`dieting-and-muscle`), under Fat Loss | **Made:** a solid vermilion column standing through a thin orange ring on a mustard ground, above a navy base with a faint muscle engraving | A faint unlabeled anatomical engraving of a muscle |
| Appetite and Compensation (`appetite-and-compensation`), under Fat Loss | **Made:** a vermilion wave curling back on itself to a small mustard disc, with a tiny engraved pendulum, on pale blue above navy (a cream border was cropped off) | A faint engraving of a pendulum mid-swing |

### Avoid

Recreating or closely imitating any existing cover or artist; photographs or realistic renders of athletes or gyms; faces with features; glossy 3D, neon or gradients that glow; clip-art icons (dumbbell emoji style); more than one focal motif; busy backgrounds; text, letters, numbers or watermarks; chemical symbols, formulas or molecule diagrams; borders, margins, mats or a visible paper edge; mockups (the print framed, on a wall or in a room) (the print runs full-bleed, with the paper filling the image to every edge); drop shadows.

### Placements

- **Theme images:** square and full-bleed, with the motif inside the central two-thirds (the share card crops the sides). Bold flat shapes read well at 240px, so keep collage detail secondary.
- **Banner** (2048×835, behind the white site title): a deep navy ground (not cream, or the white title disappears), with the shapes along the edges and the middle left quiet. **Made:** running-track lane arcs in vermilion, mustard and sky blue (one ink per theme family) sweep in from the left and curve along the bottom, with a small sky blue sun disc high on the right and plain speckled navy in the middle. Midjourney added a white border, which was cropped off before resizing. Prompt: `flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole wide image, a deep navy ground with concentric running-track lane arcs sweeping in from the lower left and lower right corners in bands of vermilion red, mustard yellow and sky blue, a small sky blue sun disc high on the right, the whole center and the bottom center left as plain empty deep navy, flat color, subtle paper grain, speckled worn ink, slight print misregistration, 1960s hard-edge painting and Swiss graphic design --ar 5:2 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, cream background, photograph, 3d render, glossy, neon, glow, text, letters, numbers, labels, logo, watermark, faces, people, stadium`.
- **Logo:** must read at 16–36px inside a circle (the avatar and favicons are round), on a cream ground so it stands out against the navy top bar and banner. **Made:** a sister to Contemplative Neuroscience's galaxy head: a navy head-and-neck silhouette in profile facing right, filled with nested bands of vermilion, mustard and sky blue rising from the neck into the head like track lanes, on cream paper. Prompt: `flat straight-on scan of a mid-century modern abstract screen print, the artwork alone filling the whole image, one bold silhouette of a human head and neck in profile facing right, large and centered, filled with a few thick sweeping running-track lane arcs in bands of vermilion red, mustard yellow and sky blue curving from the back of the head toward the brow, outlined in deep navy, on plain warm cream paper, simple bold shapes that still read at tiny sizes, flat color, subtle paper grain, slight print misregistration, 1960s Swiss graphic design --ar 1:1 --no text, letters, numbers, eyes, mouth, facial features, hair detail, mockup, room, wall, frame, border, photograph, 3d render, glossy, gradient, neon, glow, multiple figures, watermark`. The square source becomes `logo_sm.png` (400) and `logo-96.png`, and round-cut favicons (16, 32, `favicon.ico`), `apple-touch-icon.png` (180) and the Android icons (192, 512).
- **Wide video thumbnails or covers:** use `--ar 16:9`, with the motif centred and the sides left as plain paper so titles can sit beside it.

### Prompt Recipe

Order: **medium and era, motif, collage element, palette, composition, texture**, then the parameters. Name the inks.

```
flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole image, <one geometric motif standing in for the theme>, collaged with <one vintage
scientific engraving or technical drawing>, limited palette of <3–4 inks, e.g. vermilion red, mustard yellow and sky
blue> with deep navy on aged cream paper that fills the entire frame edge to edge, bold centered motif with open space
around it, flat color, subtle paper grain, speckled worn ink, slight print misregistration, 1960s hard-edge painting
and Swiss graphic design
--ar 1:1 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, torn edge, photograph, 3d render, glossy, neon, glow,
text, letters, numbers, chemical symbols, formulas, molecules, labels, logo, watermark, faces
```

"Full-bleed" at the start, "fills the entire frame edge to edge", "open space around it" (never "wide margins", which produces a border) and the border words in `--no` keep the paper running to the edge. Words like "print" and "poster" also tempt Midjourney into mockups: the artwork framed, hung on a wall or sitting in a room. "Flat straight-on scan of … the artwork alone filling the whole image", "Swiss graphic design" (not "Swiss poster design") and the room words in `--no` prevent that. If mockups persist, add `--style raw`. The prompts here are wrapped for reading; paste each as one line.

Once a few covers exist that you like, use two or three of them as `--sref` style references to keep the set consistent (only images made for this site, never the reference covers). Generate several, and pick the one that reads at 240px and keeps the motif inside the middle two-thirds.

**Style references (`--sref`) in practice:**

- **Which images:** references from the same family, so siblings share inks and line work. Strength and its topics: `hypertrophy` and `strength-and-health` (vermilion). Supplements and its topics (Creatine, Protein, Caffeine): `supplements` and `creatine` (mustard). Cardio and its topics (Intervals, Fitness and Longevity, Lifting and Cardio): whichever of them is made first (sky blue). Recovery, Cold and Heat, and Sleep: `recovery` and `cold-and-heat` (teal). Fat Loss and its topics: `fat-loss` (burnt orange).
- **Order:** make a parent's image with its sub-themes' images as references, or the first of a family and then use it for the rest. Intervals waits for Cardio.
- **Weight (`--sw`):** about 150 for a sibling in the same family; about 50 when borrowing only paper texture and print feel from another family (for example a Supplements image behind a Strength prompt).
- **Ground:** references pull the ground colour with them. Cream references make a navy banner come out light, and the navy banner makes a cream theme image come out dark. When the ground differs, keep the weight low (80–100), state the ground firmly in the prompt and add the wrong ground to `--no` (`cream background`).
- **The images:** the site isn't public yet, so upload the 800px files from `sites/training/public/assets/images/themes/` to Midjourney and use those URLs. Once the site is live, `https://trainingevidence.com/assets/images/themes/<theme_key>.webp` works too.
- The reference sets the style, not the subject: the prompt still has to describe the new motif in full.

**Example: Strength**

```
flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole image, a barbell seen end-on as three stacked concentric discs balanced on a narrow
vermilion triangle, collaged with a faint 19th-century technical drawing of a lever and fulcrum in fine black line,
limited palette of vermilion red, mustard yellow and sky blue with deep navy on aged cream paper that fills the
entire frame edge to edge, bold centered motif with open space around it, flat color, subtle paper grain, speckled
worn ink, slight print misregistration, 1960s hard-edge painting and Swiss graphic design
--ar 1:1 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, torn edge, photograph, 3d render, glossy, neon, glow,
text, letters, numbers, chemical symbols, formulas, molecules, labels, logo, watermark, faces
```

**Example: Cardio**

```
flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole image, a runner in profile reduced to flat geometric shapes and repeated five
times in staggered overlapping layers like a motion echo, each layer a different ink, beneath a large sky blue sun
disc, collaged with a faint Victorian chronophotography strip, limited palette of sky blue, burnt orange, mustard and
teal with deep navy on aged cream paper that fills the entire frame edge to edge, bold centered motif, flat color,
paper grain, speckled worn ink
--ar 1:1 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, torn edge, photograph, 3d render, glossy, neon, glow,
text, letters, numbers, logo, watermark, facial features
```

**Example: Supplements** (the prompt behind the current image)

```
flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole image, a scoop seen from above as a large mustard yellow disc holding
a small heap of sky blue and vermilion dots, with a short thick navy arc for the handle, collaged with a faint
fine-line technical drawing of concentric measuring rings and ruled guide lines like an old engineering blueprint,
limited palette of mustard yellow, sky blue and vermilion red with deep navy on aged cream paper that fills the
entire frame edge to edge, bold centered motif with open space around it, flat color, subtle paper grain, speckled
worn ink, slight print misregistration, 1960s hard-edge painting and Swiss graphic design
--ar 1:1 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, torn edge, photograph, 3d render, glossy, neon, glow,
text, letters, numbers, chemical symbols, formulas, molecules, labels, logo, watermark, faces
```

**Example: Creatine** (the prompt behind the current image)

```
flat straight-on scan of a full-bleed mid-century modern abstract screen print, the artwork alone filling the whole image, a stepped pyramid of small stacked squares and faceted crystal
shapes in mustard yellow and ochre, rising beneath a large sky blue disc, collaged with a faint 19th-century
mineralogy engraving of a single quartz crystal in fine black line, limited palette of mustard yellow, ochre and sky
blue with deep navy on aged cream paper that fills the entire frame edge to edge, bold centered motif with open
space around it, flat color, subtle paper grain, speckled worn ink, slight print misregistration, 1960s hard-edge
painting and Swiss graphic design
--ar 1:1 --no border, margin, paper edge, mat, frame, mockup, room, wall, interior, furniture, gallery, hanging, easel, perspective, shadow, vignette, torn edge, photograph, 3d render, glossy, neon, glow,
text, letters, numbers, chemical symbols, formulas, molecules, labels, logo, watermark, powder, spoon, faces
```

These two were the first finished Training Evidence images; see "Style references" above for which references to use for each family.
