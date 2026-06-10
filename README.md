# comfy-demo

Test assets for the [photobooth_AI](https://github.com/AMRIZH/photobooth_AI) ComfyUI benchmark notebook.
Cloned automatically by `comfyUI-colab-benchmark.ipynb`; all images are copied into ComfyUI `input/` before benchmarking.

---

## Workflow → Image mapping

### `deteksi.json`
| Node | Class | Image |
|------|-------|-------|
| 20 | `LoadImage` | `man_with_glasses.jpeg` — face photo for glasses detection (person wearing glasses, so the detection branch is exercised) |

### `master_faceswap_normal.json`
| Node | Class | Image | Role |
|------|-------|-------|------|
| 78 | `LoadImage` | `man_without_glasses.jpeg` | Source face (image1 → head to transplant; no-glasses persona) |
| 162 | `LoadImage` | `body.jpeg` | Target body template (image2 → body to keep) |

### `master_faceswap_glasses.json`
| Node | Class | Image | Role |
|------|-------|-------|------|
| 78 | `LoadImage` | `man_with_glasses.jpeg` | Source face (image1 → head to transplant; glasses persona, matches `deteksi.json`) |
| 162 | `LoadImage` | `body.jpeg` | Target body template (image2 → body to keep) |

### `master_tryon.json`
| Node | Class | Image | Role |
|------|-------|-------|------|
| 78 | `LoadImage` | `garment.jpeg` | Garment / outfit reference (image1 → outfit to extract) |
| 162 | `LoadImage` | `pose_ref.png` | Fixed pose reference for outfit extraction pass |
| 164 | `LoadImage` | `body.jpeg` | Person photo (image1 for the cloth-transfer pass) |

---

## Image assets

All images required by the workflows above are committed to this repo:

| Filename | Description |
|----------|-------------|
| `man_with_glasses.jpeg` | Portrait of a man wearing glasses |
| `man_without_glasses.jpeg` | Portrait of a man without glasses |
| `body.jpeg` | Full-body photo (used as the faceswap target body and the try-on person photo) |
| `garment.jpeg` | Garment/outfit reference image for try-on |
| `pose_ref.png` | Fixed pose reference (copied from `dev/pose_ref.png` in the main repo) |

---

## Notes

- The workflow JSONs are in **ComfyUI API format** (ready to POST to `/prompt`).
- They are identical in structure to `src/lib/server/workflows/*.json` in the main app — do not edit node IDs here without syncing both locations.
- In production, the captured selfie, garment, and pose images are uploaded dynamically by `pipeline.ts` via `/upload/image` before each run; the static copies here are only for benchmark purposes.
