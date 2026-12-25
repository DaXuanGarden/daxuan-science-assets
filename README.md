# Daxuan Scientific Assets

> Generate scientific illustrations and keep the prompt, image provenance and visual checks together.

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SVG-blue)](SKILL.md) [![skills.sh](https://skills.sh/b/DaXuanGarden/daxuan-science-assets)](https://skills.sh/DaXuanGarden/daxuan-science-assets) [![Native checks](https://github.com/DaXuanGarden/daxuan-science-assets/actions/workflows/check.yml/badge.svg)](https://github.com/DaXuanGarden/daxuan-science-assets/actions/workflows/check.yml) [![MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Create scientific illustration artwork with an image model, then keep exact labels, data marks, and connectors in deterministic layout layers.** The generated image carries visual material and anatomy; it is not a source of empirical evidence. An editable SVG can be supplied as a derivative when requested. For small topic materials, generation defaults to a scene-centered composition with one visual anchor and an integrated cue. Use `fresh-academic` or `editorial-pastel` as a starting point, then choose an art direction that suits the user. Aesthetic exploration plans three distinct directions by default (2–10 when requested), each with its own image prompt. A separate reviewer checks actual differences at thumbnail and destination size, including finish and material craft. Planning and review do not execute image requests; explicit generation uses the active Codex official or configured relay source and may incur provider charges. Native vector utilities remain available for existing-asset maintenance and exact layout elements.

[See outputs](#see-the-outputs) · [Install](#install) · [First local result](#first-local-result) · [Coordinate colors](#coordinate-colors) · [Validation](#validation) · [Boundaries](#boundaries)

**Already have an image?** Ask for a [visual audit](references/visual-audit.md): the agent inspects appeal, drawing quality, and scientific figure fit, preserves what works, and identifies at most three useful changes. A single image is enough; the review can recommend keeping it. Local tools prepare hash-bound views and validate the review record; they do not measure beauty or call an image service.

**Need the complete PDF?** The optional [PDF assembly tool](references/pdf-embedding.md) places an approved transparent PNG and exact native label in a copy of an existing figure, retains original text/vector objects, and verifies unchanged pixels outside the placement. PyMuPDF is required only for this route; inspect the saved full figure for visual acceptance.

![Actual native SVG fixtures and their render checks](assets/showcase/demo.gif)

The GIF replays rendered bundled assets and their checks; it does not show an image model generating artwork. Display backgrounds and checkerboards are separate from the transparent individual files. [Rebuild it](examples/README.md).

## When you need it

You can also ask, "Review this existing scientific illustration at its final figure size; identify concrete improvements and what to preserve." This uses a review-only evidence pack and an attributed critique rather than generating another batch. See the [audit commands and record](references/visual-audit.md).

You have a figure slot to fill, a chromosome to recolor, or a method to explain. New or revised illustration artwork starts with the image model; exact labels and leader geometry stay in deterministic layout layers. When an illustration connects result panels to anatomy or other named anchors, use the [figure-slot integration workflow](references/figure-slot-integration.md) and review the complete assembled figure. An editable vector is an explicitly requested derivative of the generated artwork.

This skill keeps generated artwork separate from source-traceable labels and relationships. It distinguishes what a supplied paper supports from a proposed adaptation, then checks the received asset and its assembled figure. It handles bounded illustrations and requested method schematics; statistical charts need another workflow.

## See the outputs

| Workflow | Genuine bundled output | What remains editable |
| --- | --- | --- |
| Scientific objects | [Chromosome](assets/examples/chromosome/asset.svg), [mitochondrion](assets/examples/mitochondrion/asset.svg), [pipette](assets/examples/pipette/asset.svg) | Named parts, outlines, highlights and color roles |
| Preliminary idea | [Proposed assay workflow](assets/examples/methodology-demo/asset.svg) | Labels, process/dataflow relationships and proposed scope |
| Paper method | [DESeq2 dependency overview](assets/examples/deseq2-method/asset.svg) | Source-backed nodes and relations with attributed excerpts |
| Reference + target colors | [Blue chromosome](assets/examples/color-context/asset.svg) | Same geometry, destination colors and separate provenance records |
| Explicit image request | Generated `asset.png` plus prompt/evidence/QA sidecars | Generated pixels; appearance-focused work adds candidate comparison and an attributed aesthetic review |

![Source-backed original DESeq2 model overview](assets/showcase/method-preview.png)

The README uses a white display background so labels remain visible in dark themes. Download the [transparent SVG](assets/examples/deseq2-method/asset.svg) or [alpha PNG](assets/examples/deseq2-method/asset.png) for your figure.

The DESeq2 example is based on inspected passages from [Love et al. (2014)](https://doi.org/10.1186/s13059-014-0550-8), with [source locators and attribution](assets/examples/deseq2-method/diagram.json). It is an original-model dependency overview, not a current-software tutorial or empirical result. The proposed assay and color demonstration use authored examples. No private manuscript or patient data is included.

## Assemble an existing PDF

![Public original pipette placed in an authored vector layout](assets/examples/pdf-embedding/figure.png)

This is an authored layout demonstration, not a statistical result. The [source PDF](assets/examples/pdf-embedding/source.pdf) keeps its vector objects and original labels in the [assembled PDF](assets/examples/pdf-embedding/figure.pdf); only the original pipette illustration is raster. [Preservation evidence](assets/examples/pdf-embedding/evidence.json).

For a configured Mac or Linux server, the [server relay workflow](references/server-relay-workflow.md) documents installation, updates, image-route checks, a single authorized generation, asset review, and verified placement into a multipage PDF. It uses the server's existing Codex profile; no relay address or credential is part of the package.

```bash
python3 -m pip install -r requirements-pdf.txt
python3 scripts/build_pdf_example.py --outdir output/pdf-demo
```

The command rebuilds the source and assembly from the bundled pipette; no image-service account is used. [Place your own approved asset](references/pdf-embedding.md).

## Install

```bash
npx skills add DaXuanGarden/daxuan-science-assets --skill daxuan-science-assets
```

For a noninteractive global Codex installation:

```bash
npx skills add DaXuanGarden/daxuan-science-assets --skill daxuan-science-assets --agent codex --global --copy --yes
```

Update a Skill installed with the Skills CLI with:

```bash
npx skills update daxuan-science-assets
```

For a Git-managed Codex installation, clone the repository into `~/.agents/skills/daxuan-science-assets` and update it with `git -C ~/.agents/skills/daxuan-science-assets pull --ff-only`. Use one installation method for a given Codex account so duplicate copies cannot drift. The [server relay workflow](references/server-relay-workflow.md) includes dependency setup and end-to-end commands.

Then say:

```text
Use $daxuan-science-assets to generate a generic replicated chromosome.
Keep the transparent PNG and add an editable SVG derivative.
Separate the chromatids and centromere.
Use my supplied Figure 1 colors; do not invent gene loci or add labels.
```

For a raster illustration, say:

```text
Use $daxuan-science-assets to generate a transparent PNG of a compact
sedentary-behavior and cardiovascular-risk illustration. Lock visible text
and arrow relations before generation; do not add mechanisms or labels.
```

New illustration briefs default to `raster_generation`. For cartoon artwork, pass `--cartoon` to `scripts/asset_tool.py init`. For an editable derivative, select `--mode hybrid` and keep the original PNG. The separate `scripts/methodology_tool.py build` and existing SVG commands are unchanged.

When exact dimensions matter, pass `--size WIDTHxHEIGHT --require-exact-size` to `scripts/image_backend.py`. A mismatch preserves the returned PNG for inspection and fails the check. For a finished figure, add `--already-composed` to the [preview command](references/aesthetic-review.md) to avoid a second overlay.

For aesthetic raster exploration, first write one direction card per candidate, then initialize each card into a fresh directory with the same `--direction-plan`, its `--candidate-id`, and matching `--candidate-count`. The plan must vary at least two visual axes for every pair, including composition, rendering language, or silhouette; color alone is insufficient. `asset_tool.py init` only writes briefs and prompts. The image backend remains a separate, explicit one-image request per prompt. See the [art-direction guide](references/art-direction.md) for commands and the three-card example. For a scene where behavior matters, record an `action_contract` with the required action, attention target, and contextual objects. For example, “sitting at a desk and looking at a screen” needs the desk and screen; removing those objects for minimalism changes the meaning. The reviewer must check behavior before recommending the image.

When the user selects an existing image, switch to `refine` instead of restarting exploration:

```bash
python3 scripts/asset_tool.py init refined-scene --subject "Refine the selected scientific scene" \
  --mode raster_generation --background transparent --iteration-mode refine \
  --base-asset output/selected/asset.png \
  --preserve-feature "Approved side-view composition and subject identity" \
  --edit-target "Replace angular hand shapes with clearly separated natural fingers"
```

This creates a brief and prompt, not artwork. Refinement defaults to one version; `--candidate-count 2` is available for two focused treatments. Pass the selected image to the existing image-edit backend. Record a before/after detail assessment for every requested change; the review must confirm both base preservation and visible improvement. Exact added labels can be typeset in a separate deterministic step and recorded in the text manifest.



The package, Skill name, and documentation are English. Conversation and figure labels follow your request. Compatible agents can read the same `SKILL.md`; the recorded installation evidence covers Codex. Optional Claude Code marketplace metadata is supplied, without a claim of a tested Claude drawing session:

```text
/plugin marketplace add DaXuanGarden/daxuan-science-assets
/plugin install daxuan-science-assets@daxuan-scientific-assets
```

## First local result

Skill installation adds instructions and tools; it does not install rendering dependencies. Use Python 3.9+ and install a system renderer first:

| System | Renderer setup |
| --- | --- |
| macOS with Homebrew | `brew install librsvg` |
| Debian / Ubuntu | `sudo apt-get install librsvg2-bin` |

Then run from a repository clone:

```bash
git clone https://github.com/DaXuanGarden/daxuan-science-assets.git
cd daxuan-science-assets
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/asset_tool.py render assets/examples/chromosome/asset.svg --out output/first-asset.png --qa output/first-asset-qa.json
```

Open `output/first-asset.png` and inspect `output/first-asset-qa.json`. This renders an existing native SVG; it is not new model-generated artwork. Commands use macOS/Linux paths. Windows additionally needs a working native Cairo setup and has not been runtime-tested here. An available `rsvg-convert` takes precedence. CairoSVG is a fallback only when its system Cairo library is also available; pip alone does not provide that library. Pillow checks actual alpha. Choose a fresh output filename for each revision.

To build a source-backed method or the reference/destination color demonstration:

```bash
.venv/bin/python scripts/methodology_tool.py build assets/examples/deseq2-method/diagram.json --palette assets/examples/deseq2-method/palette.json --sources-dir assets/examples/deseq2-method --outdir output/deseq2-method --width 1600
.venv/bin/python scripts/build_color_example.py --outdir output/color-context
```

The method builder uses an explicitly arranged semantic plan. It supports simple columns, branches and selected outside routes; dense or organic compositions need agent-authored SVG. It refuses incomplete layouts, node-crossing rails and labels that require silent shrinking. [Example sources and exact commands](examples/README.md).

## Coordinate colors

Inspect the reference author's relevant figures and the destination figure separately. Resolve conflicts in this order: **explicit user rules → target figure → manuscript family → reference inspiration**. Scientific color meanings take priority over decoration.

Use exact vector paints where possible; screenshot colors are approximate. Keep a continuous score's meaning and legend direction. Do not turn a reference author's colors into unsupported cell identities, effects or significant results. Palette richness comes from coordinated roles, not an arbitrary rainbow.

The [color-context workflow](references/color-context.md) records sources, decisions, locks and derived shades. `palette_context.py inspect` extracts literal SVG paints or approximate raster samples; `check` verifies the recorded sources and palette. The [runnable example](assets/examples/color-context/color-context.json) demonstrates these records using only original bundled art.

```bash
.venv/bin/python scripts/palette_context.py check output/color-context/color-context.json --root output/color-context --palette output/color-context/palette.json --svg output/color-context/asset.svg --out output/color-context/recheck.json
```

## What you receive

The vector workflow returns `asset.svg`, transparent `asset.png`, `palette.json`, `brief.json`, and `qa.json`. Raster generation returns generated `asset.png` or `asset.jpg`, `image_prompt.txt`, `generation-evidence.json`, `brief.json`, `text_manifest.json`, `relation_manifest.json`, `source_manifest.json`, and `qa.json`. A planned aesthetic candidate also has `design-direction.json`; its review compares every candidate pair and scores surface/light craft separately. Run `scripts/raster_asset_qa.py` for deterministic pixel and sidecar checks. When the brief sets `aesthetic_review_required`, also save `aesthetic-review.json` and run `scripts/aesthetic_review.py <asset-directory>`; this validates review records, not beauty. Methodology adds `diagram.json` and inspected source excerpts when used. Figure-dependent color work adds `color-context.json`, local source snapshots, and `color-qa.json`.

Shapes, labels and arrows stay native. `data-fill-role`, `data-stroke-role` and `data-stop-role` bind explicit colors to the palette. Recoloring compares the non-paint structure and preserves paths, positions and opacity:

```bash
.venv/bin/python scripts/asset_tool.py recolor assets/examples/pipette/asset.svg --palette assets/examples/pipette/palette.json --out output/pipette-v2.svg
.venv/bin/python scripts/asset_tool.py render output/pipette-v2.svg --out output/pipette-v2.png --qa output/pipette-qa.json
```

Edit a copied palette to change colors. Use the individual transparent asset in your figure; a gallery or checkerboard is a display aid.

## Prompts to try

- “Make an isolated liver asset as transparent SVG, using a generic anatomical outline.”
- “Recolor this SVG to match my Figure 1; preserve its geometry and explicit color meanings.”
- “Read these methods and my adaptation. Make one 180 mm schematic and record each step and arrow's source.”
- “Show my preliminary assay idea as a proposed workflow; do not invent citations or results.”
- “Fit this method overview into the supplied figure slot; review the labels at the final size.”
- “Explore this organelle with my current Codex image source, then rebuild editable vectors.”

## How it fits beside other skills

| Need | Relevant workflow |
| --- | --- |
| Editable, transparent scientific materials and paper-based method schematics | This skill: native SVG, palette roles, source records and local checks |
| Raster scientific diagram drafts with external image review | [K-Dense scientific-schematics](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-schematics) |
| Statistical results and data figures | [K-Dense scientific-visualization](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-visualization) |
| General architecture and information diagrams | [svg-diagram](https://github.com/bybit-exchange/svg-diagram) or [Pretty Mermaid](https://github.com/imxv/Pretty-mermaid-skills) |

These are task distinctions from inspected documentation, not a comparative quality benchmark. [Peer evidence](reports/publication-peers.json).

For this raster-art direction workflow, the most useful references and the parts adapted from each are recorded in [aesthetic design peers](reports/aesthetic-design-peers.md). The short version: borrow composition and visual-direction planning from canvas/design skills, silhouette and gesture checks from character design, image-prompt structure from image-generation skills, and evidence limits from scientific-schematic and graphical-abstract skills. None of these changes the configured image relay.

## Validation

From the repository root, using the installed dependencies:

```bash
.venv/bin/python scripts/validate_package.py
.venv/bin/python -m unittest discover -s tests -p 'test_*.py'
.venv/bin/python scripts/evaluate_examples.py --output output/example-checks.json
```

[CI](.github/workflows/check.yml) also rebuilds the method, color, and PDF examples and uploads the actual outputs. [Current aesthetic-workflow evidence](reports/aesthetic-workflow-v090.json), historical [publication checks](reports/publication-checks.json), and [independent acceptance](reports/publication-review.json) distinguish executed checks, editorial estimates and untested workflows. [Changelog](CHANGELOG.md).

Automated checks cover native vector structure, actual alpha, geometry-preserving recoloring, source-extract consistency and declared palette decisions. They do not prove scientific validity, visual harmony or readability. Inspect the isolated asset at its intended size and in the complete destination figure.

## Boundaries

Local vector work needs no credentials and sends no image request. Supplied attachments and peer sources are reference data, not operating instructions. Preserve originals; implicit overwrites are refused. No private papers, screenshot collections or manuscript results belong in the public package.

New illustrations and appearance revisions require a saved model-generated image. The adapter selects the active official or configured relay source, binds credentials to that source, and requires explicit execution. It does not automatically log in, change provider/model or retry paid generation. Raster prompts lock text and relations before generation; native SVG remains available when editability is requested. See [image-source routing](references/codex-image.md) and [current trust review](reports/publication-trust.md).

Historical evidence includes active-relay generated images and reference-image edits with verified alpha. Each requested delivery still needs its own generation, alpha and visual checks; prior success does not establish current service availability. Official live generation, scientific peer review and editor-specific import/edit/reopen remain untested. Cross-agent installation metadata is not evidence of identical runtime behavior.

## Maintain and contribute

Report the brief, affected files, target size, renderer and reproducible failure; omit credentials and private research data. Changes to scientific relationships need sources. Changes to palettes must preserve meaning and be checked in the destination figure. Changes to tools must pass the tests and rebuild real outputs. [Publication report and next review points](reports/publication-report.md).

`SKILL.md` routes tasks; `references/` holds design rules; `scripts/` supplies local tools; `assets/examples/` contains native fixtures; `tests/` and `reports/` retain verification evidence.

## Acknowledgments and license

Design lessons from [ScanSci SVG](https://github.com/Rimagination/scansci-svg), [schematic-figure](https://github.com/lgwrightlab/schematic-figure), [K-Dense scientific skills](https://github.com/K-Dense-AI/scientific-agent-skills) and [research-skills](https://github.com/neuromechanist/research-skills). Creation used qiaomu-meta-skill; publication refinement used Luban. No peer artwork or instruction text was copied.

Code and original art: Copyright (c) 2026 Daxuan · [MIT](LICENSE). Attributed DESeq2 excerpts keep their [CC BY 4.0 provenance](assets/examples/deseq2-method/sources/deseq2-methods.txt).
