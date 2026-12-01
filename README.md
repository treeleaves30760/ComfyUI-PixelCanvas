# PixelCanvas for ComfyUI

Trace an image into editable pen strokes. Pick a stroke by ID, split it, then restyle or bend just one piece. Render the result as an `IMAGE` and paint-coverage `MASK`, or export the drawing as JSON and keep editing without the original image. To change the photograph rather than its linework, use **Recolor Photo Region**.

This repository is the home of the PixelCanvas ComfyUI nodes. The drawing engine is the [PixelCanvas core](https://github.com/treeleaves30760/pixelcanvas) (also the Claude Code / Codex / agy plugin); the CodefyUI nodes live in [codefyui-pixelcanvas](https://github.com/treeleaves30760/codefyui-pixelcanvas).

## Install

You need a working ComfyUI installation (including its PyTorch), Git, and the Python **that runs ComfyUI**. Stop the server. If `custom_nodes/comfyui_pixelcanvas` was installed by the old `pixelcanvas install-comfyui` command (removed from the core), **move it outside every `custom_nodes` directory first**. Do the same for any earlier copy of this pack. The node IDs are shared; renaming an old folder inside `custom_nodes` does not disable it.

**macOS / Linux** — set these paths to your installation:

```sh
COMFY=/absolute/path/to/ComfyUI
PY="$COMFY/.venv/bin/python"
"$PY" -m pip install -r https://raw.githubusercontent.com/treeleaves30760/ComfyUI-PixelCanvas/main/requirements.txt
git clone --depth 1 https://github.com/treeleaves30760/ComfyUI-PixelCanvas.git "$COMFY/custom_nodes/ComfyUI-PixelCanvas"
```

**Windows portable** — from the `ComfyUI_windows_portable` directory in PowerShell:

```powershell
.\python_embeded\python.exe -m pip install -r https://raw.githubusercontent.com/treeleaves30760/ComfyUI-PixelCanvas/main/requirements.txt
git clone --depth 1 https://github.com/treeleaves30760/ComfyUI-PixelCanvas.git .\ComfyUI\custom_nodes\ComfyUI-PixelCanvas
```

[requirements.txt](requirements.txt) pins the **PixelCanvas core** to a full Git revision, not a PyPI version. Only the node pack belongs in `custom_nodes`; the core belongs in the host's Python environment. Do not run a second node installer. If you already cloned this repository into `custom_nodes`, use the host Python with `-m pip install -r /path/to/ComfyUI-PixelCanvas/requirements.txt` and skip the clone above. Restart ComfyUI and search for **PixelCanvas**. If nodes are missing, check the startup log and run the host Python with `-c "import torch, pixelcanvas.stroke_flow, pixelcanvas.stroke_sculpt, pixelcanvas.photo_flow"` outside a PixelCanvas checkout.

### Upgrading from another core build

Two source builds can both identify as `pixelcanvas==0.8.0`. If Split or Pick is missing, compare `vcs_info.commit_id` below with the 40-character revision in this clone's `requirements.txt`. A missing `direct_url.json`, a local path, or a different SHA is not proof of the pinned VCS install. From **this clone**:

```sh
"$PY" -c "from importlib.metadata import distribution; print(distribution('pixelcanvas').read_text('direct_url.json'))"
"$PY" -m pip install -r requirements.txt
"$PY" -m pip install --force-reinstall --no-deps -r requirements.txt
"$PY" -c "from pixelcanvas.stroke_sculpt import split_path; from pixelcanvas.stroke_pick import nearest_paths"
```

For Windows portable, from `ComfyUI_windows_portable`:

```powershell
$req = '.\ComfyUI\custom_nodes\ComfyUI-PixelCanvas\requirements.txt'
.\python_embeded\python.exe -m pip install -r $req
.\python_embeded\python.exe -m pip install --force-reinstall --no-deps -r $req
.\python_embeded\python.exe -c "from pixelcanvas.stroke_sculpt import split_path; from pixelcanvas.stroke_pick import nearest_paths"
```

The first install resolves normal dependencies. The forced pass replaces **only the pinned core**, not PyTorch or the rest of ComfyUI. Restart the host after changing either package.

## Try a split without uploading an image

Drop **[Split one stroke.json](example_workflows/Split%20one%20stroke.json)** into the editor and queue it. It starts with a portable drawing embedded in the graph. The example splits the `table` path halfway, calls the suffix `table-right`, and doubles its width and changes its ink to orange; the left half and the cup keep their original ink. On **PixelCanvasSplit**, `path_id` identifies the stroke, `new_id` must be unused, and `at` is a fraction of its length strictly between 0 and 1. The prefix keeps its ID.

To locate a line in your own drawing, give **PixelCanvasPick** one document, `x`, `y` and `radius` in source pixels. Read its `report` with **Preview as Text** to see candidate IDs, projected points, distances, `at` values and `can_split`. For an eligible first hit, link its `path_id` and `at` outputs to Split's corresponding inputs. No hit yields an empty ID and `at=0`. If the first hit cannot split, the node keeps that ID but returns `at=0` on the socket; its true fraction is still in the report. It does not fall back to a different stroke. Review the report before applying the edit.

## Trace and edit your own image

1. Drop **[Trace and edit strokes.json](example_workflows/Trace%20and%20edit%20strokes.json)** into the editor. Replace `example.png` in **Load Image** with your own photo or drawing and queue the graph. It traces edges, colors the strokes teal, and previews them on warm paper.
2. Connect `Trace.documents` to **Inspect Strokes** and `Inspect.summary` to **Preview as Text**. Choose an ID and note its anchor (in source pixels). In Edit choose `selection=ids`, enter the ID in `path_ids`, then set `operation=style` with a new `color` or `width_scale`. For a bend, use `operation=bend` and set `move_x` / `move_y` in **source pixels**; the endpoints stay fixed.
3. Connect `Inspect.json` to **Preview as Text** and copy the document into **Import Strokes** in a fresh graph. Connect Import to Render. This is the same format as the [portable-strokes CLI](https://github.com/treeleaves30760/pixelcanvas/blob/e7123f7d8760fe0ad78d7b0071f413210173c40e/skills/pixelcanvas/portable-strokes.md): `pixelcanvas strokes render drawing.json --out proof.png` renders a single exported drawing.

### Other workflows

- **[Recolor a photo region](example_workflows/Recolor%20a%20photo%20region.json)**: upload [example_inputs/mug.png](example_inputs/mug.png) (or your own photo), pick a seed inside the object on the **0–1000** x/y axes, set the target color, and queue. The template turns the orange glaze violet (seed 440, 520; `#8546A8`; tolerance 48). The second preview is the selected region. Reduce `tolerance` if it spills into the background.
- **[Re-ink the mug glaze](example_workflows/Re-ink%20the%20mug%20glaze.json)**: upload [example_inputs/mug.png](example_inputs/mug.png) with **Load Image**. PixelCanvas drew this mug itself with its own brush and shape tools ([script](example_inputs/make_mug.sh)); no photo or image model. `Recolor.mask` selects whole traced strokes for Edit. The graph changes the drawing, not the photo pixels. A segmentation mask of the same size also works.
- **[trace_edit_api.json](api_prompts/trace_edit_api.json)** is a `POST /prompt` request body, **not** an editor workflow. Set `prompt["1"].inputs.image` to an image already in the host's input list. From the pack root, `curl --json @api_prompts/trace_edit_api.json http://127.0.0.1:8188/prompt` queues it. In `/history/<prompt_id>`, `outputs["5"].images` identifies the preview and `outputs["6"].text[0]` is the portable JSON.
- **[recolor_region_api.json](api_prompts/recolor_region_api.json)** is the API body for the glaze recolor: put `mug.png` in the host's input directory and post it the same way. It saves the edit and its mask.

### Port conventions

- **Trace** accepts strided RGB `[B,H,W,3]` torch tensors: `uint8` or finite `float16`, `bfloat16`, `float32`, `float64` in `[0,1]`. Use 1–8 frames, sides 1–4096, at most 4,194,304 pixels **total**. One immutable drawing per frame, in input order. Trace analyzes at up to 512 pixels on the long edge and maps coordinates back to the original canvas.
- **Select** isolates matching whole paths; **Edit** preserves unselected paths. Box `x0,y0,x1,y1` tests the half-length anchor, inclusive on left/top and exclusive on right/bottom. An optional `MASK` on Edit intersects that selection (`>=0.5` at the anchor, exact `[B,H,W]`, no broadcast). `all` / `box` can act on batches; ID-based operations require a single frame because IDs belong to individual drawings.
- **Render** returns CPU `float32` RGB `[B,H,W,3]` and coverage `[B,H,W]` in `[0,1]`. Coverage is independent of the paper color. Connect a matching `reference` RGB batch to paint directly on a photo instead of solid paper. **Recolor Photo Region** returns photo RGB and a selection mask instead.
- **Import / Inspect** exchange `pixelcanvas.stroke-paths` v1 JSON: one object for a single frame, an array of equal-size drawings for a batch. Points and diameters use source pixels. Import takes text, not a filename; 8 MiB per document, 16 MiB per batch.

The templates need no model, account or service. A local generator's decoded RGB `IMAGE` can replace Load Image. For an opaque RGBA result use stock **Split Image with Alpha** (`SplitImageWithAlpha`), output **0 = IMAGE**. For transparent content first composite onto the intended background; splitting only drops alpha. For example, [ComfyUI v0.46.4's OpenAI GPT Image node](https://github.com/Comfy-Org/ComfyUI/blob/4fcb66254e833ef1f22a81f8bcdd033b57579618/comfy_api_nodes/nodes_openai.py#L108-L146) returns RGBA even for an opaque result. No template invokes a partner node. Save an approved RGB image once and iterate locally.

## Development

With torch and the pinned core installed, run `python -m pip install pytest` and `python -m pytest -q --confcutdir=tests tests` from the repository root. Tests use generated tensors and the real CPU tracing/painting engine; no checkpoints, photo downloads or ComfyUI server needed. To test against a local core checkout instead of the pin, put it first on `PYTHONPATH`. Licensed under the [MIT License](LICENSE).
