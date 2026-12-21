# Tempest Roc — Claude Code Build Brief for Three.js

Paste this brief into Claude Code with the root of your Three.js game open.

---

## Mission

Build **Tempest Roc**, an original, game-ready celestial storm eagle: a colossal, ancient sovereign of the heavens, inspired by the authority and storm symbolism associated with Indra Dev. It must read as a believable eagle transformed into a divine being—not a phoenix, griffin, mechanical bird, or ordinary eagle with gold paint.

This is an implementation task, not a concept-art description. First inspect the repository, identify its Three.js version, rendering setup, asset conventions, animation system, and coding style. Integrate with the existing game where practical. Do not replace or restructure unrelated systems. If this repository has no usable Three.js scene, create a small runnable demo alongside a reusable creature module and document how to launch it.

## Deliverables

1. A reusable, importable Tempest Roc model module, integrated with the game's existing conventions.
2. A complete, inspectable presentation that can show front, side, rear, three-quarter, head, eye, feet/talons, spread-wing, underwing, and feather close-up views. Prefer camera controls or named camera presets over duplicating the creature.
3. Lightweight idle animation and controllable wing pose, plus storm effects that can be disabled independently.
4. Brief usage documentation: how to instantiate, add to a scene, set scale/pose, update per frame, and dispose of resources.
5. A runnable preview or a clearly documented integration example. Do not leave placeholder geometry, TODOs, or a design-only mockup.

## Model and silhouette

Create a grounded hero pose for a creature approximately 25–35 metres tall in its fictional world. Use a single documented scale convention so the game can position and animate it consistently. The silhouette must remain recognizable from a distance and still hold up in close views.

Prioritize athletic eagle anatomy: deep chest; distinct, defined abdomen; broad shoulders; separate neck and head; muscular thighs and long powerful legs; large articulated feet; four convincing toes per foot with a rear toe; and long, sharply hooked talons. Give the head enough size and separation to read clearly. Avoid a spherical/overweight torso, thin stick legs, tiny feet, or a short buried neck.

Build two enormous, articulated wings with readable shoulder, upper wing, elbow, wrist, and lower wing structure. Include long individually shaped primary flight feathers, layered secondaries, overlapping coverts, and detailed upper and lower surfaces. The wings should be monumental but must not make the body disappear. Add an elegant tail with individually layered feathers.

Add a skull-rooted, biological crown crest made from long backward/upward-curving feathers. It should be distinctive at gameplay distance and detailed close up; it must not resemble a human crown.

## Plumage, materials, and markings

Use physically based materials and this restrained hierarchy:

- **Ivory/pearl white:** dominant on body, chest, neck, face, and most feathers.
- **Celestial champagne gold:** selective feather shafts, crest, wing and tail accents, and rare integrated markings.
- **Silver-white:** subtle transitions and underside variation.
- **Icy white-blue/cyan:** eyes and restrained storm energy.

Keep white plumage textured and shaded, not blown out or featureless. Gold must be refined and naturally integrated into feathers—not full-body metal, armour, jewellery, or decoration. Use keratin-like beak and talon materials. Give the eyes modeled sockets, a strong brow, visible iris and pupil, corneal reflections, and controlled internal illumination; never use simple glowing spheres.

Create distinct feather families (primaries, secondaries, coverts, body, facial, crest, tail, underwing). Important feathers need a visible shaft, shaped vanes, curvature, subtle asymmetry, thickness, fine surface structure, and believable overlap. Use real geometry for close-up feathers; do not make flat painted wings, repeated identical cutouts, spikes, or scale-like body plumage. Choose a procedural, authored, or supplied asset approach that fits this repository, and keep geometry/material complexity appropriate to a game boss. If using procedural geometry, make it genuinely feather-shaped and layered rather than representing the bird with overlapping spheres.

Add rare, organic, branching vajra-inspired patterns to selected feather groups. They should follow feather direction, vary naturally, and look embedded in the plumage—not like floating symbols, tattoos, or hardware.

## Storm aura and animation

The creature itself must remain the focal point. All storm effects must be independently toggleable and must never obscure the face, silhouette, or feather detail.

- Use fine, irregular white-blue electrical filaments only along selected gold shafts, crest tips, wing edges, shoulder layers, and tail feathers.
- Add occasional short branching discharges just outside the silhouette. Use restrained cyan edges, no thick neon outlines or large idle explosions.
- Add a nearly transparent electrical haze and a few subtle sparks. Avoid large clouds, excessive bloom, and washed-out highlights.
- Animate activity with non-identical flickers and brief discharges, not a conspicuous synchronized loop. Let activity rise slightly as wings open and during a charge state.
- Add a simple idle (breathing/body settling, slight head attention, feather response) and smooth wing posing. Expose a clear update method and controls suitable for a game's animation/combat system. Keep idle, wing animation, and aura independently controllable.
- Where feasible, electrical light should softly affect adjacent feathers; do not introduce expensive per-frame lighting or unbounded particle/geometry creation.

Use deterministic randomization or a seed where it helps reproducibility. Avoid creating new materials, geometries, or event listeners every frame. Include cleanup/disposal for resources owned by the creature.

## Integration and quality bar

Use the Three.js version and module style already in the project; do not add dependencies without need. Keep the model under a single root `Object3D` so the game can position, scale, cull, and animate it. Expose clear, documented options for scale, wing pose, animation, and aura. Keep the static model beautiful with all effects disabled.

Check visual readability in bright daylight, overcast, dark storm, sunset, and neutral close-up lighting. Provide a small preview scene or presets that make all requested inspection angles easy to see. Do not add a large environment that competes with the creature.

Before finishing:

1. Run the project's relevant formatter, type check, build, and/or tests.
2. Launch the preview if the repository supports it and fix runtime or console errors.
3. Verify that every required camera/view can show the complete relevant feature, especially rear/underside wing detail and close-up talons.
4. Report the changed files, how to run/use the model, and any real limitations (for example, if a final production asset still needs artist-authored textures or rigging).

## Strict exclusions

No phoenix flames, griffin parts, mechanical construction, armour, jewellery, cartoon styling, low-poly placeholder, fat body, thin legs, tiny feet, blunt talons, buried head, porcupine plumage, fan-shaped wings, flat texture-only wings, repetitive identical feathers, thick neon outlines, or huge idle lightning explosions.

**Final test:** with the aura switched off, this must still look like an imposing, intricately feathered ivory-and-gold eagle. With the aura on, the viewer should notice the supernatural storm energy without losing sight of the creature.
