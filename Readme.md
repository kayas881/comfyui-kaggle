# ComfyUI on Kaggle

[![Open in Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://kaggle.com/kernels/welcome?src=https://github.com/kayas881/comfyui-kaggle/blob/main/comfyui.ipynb)

This notebook runs [ComfyUI](https://github.com/Comfy-Org/ComfyUI) on Kaggle's two free T4 GPUs. You name one of ComfyUI's official workflows, and the notebook downloads the models it needs and opens it through a private link.

https://github.com/user-attachments/assets/05460fcf-a32a-4402-9f8c-16056629d020

*ComfyUI at work on Kaggle's T4s: change the prompt, press Run, watch the picture appear. The wait of 24 seconds is sped up.*

> [!NOTE]
> Rewritten on 25 December 2026 for ComfyUI 0.50, and run on Kaggle's two T4s the same day with Z-Image Turbo, both with the page and with `RUN`: [results and times](#how-long-it-takes). The other workflows were only opened, on a computer without a GPU, to check that none of their models are missing. If something doesn't work, please [open an issue](https://github.com/kayas881/comfyui-kaggle/issues/new) with the messages from the last cell.

## Start

1. Open the notebook with the badge above.
2. Under *Session options* on the right, set Accelerator to **GPU T4 x2** and turn Internet **on**. Kaggle asks for a verified phone number first.
3. Choose your workflows in the first cell, then **Run All**.
4. When everything is ready, a link appears under the last cell. It opens ComfyUI with your workflow. Press **Run**.

> [!TIP]
> The first time, the page can look stuck on the ComfyUI logo. Do a hard refresh with **Ctrl+Shift+R** (**Cmd+Shift+R** on a Mac), and your workflow opens.

| The link under the last cell | Stuck on the logo? Refresh | Your workflow |
|---|---|---|
| ![The link that the notebook shows when ComfyUI is ready](images/comfyui-link.webp) | ![A dark page with the Comfy logo](images/comfyui-logo.webp) | ![ComfyUI with the Z-Image workflow](images/comfyui-workflow.webp) |

Results are saved in `/kaggle/working/output`. Download them before you stop the session, because Kaggle then empties its disk. To keep them for the next session instead, set *Persistence* to *Files only* in the same panel.

## Workflows

| Name | What it does | Download | Licence |
|---|---|---|---|
| `image_z_image_turbo_int8` (switched on) | makes pictures from text, 8 steps | 12 GB | Apache 2.0 |
| `image_flux2_klein_image_edit_4b_distilled` | changes a picture the way you describe, 4 steps | 13 GB | Apache 2.0 |
| `image_qwen_image_2_1_turbo_image_edit` | the same with Qwen-Image 2.1, 8 steps | 27 GB | [non-commercial](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE) |
| `image_qwen_image_2_1_turbo_t2i` | makes pictures from text, good at lettering, 8 steps | 27 GB | [non-commercial](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE) |
| `video_minimax_h3_t2v` | makes videos with sound from text | 43 GB | [its own](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) |
| `video_minimax_h3_i2v` | makes videos with sound from a picture | 43 GB | [its own](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) |
| `image_chrono_edit_14B` | the picture editor this repo started with | 41 GB | Apache 2.0 |

Workflows that share models download them only once: the two from Qwen need 36 GB together, the two from MiniMax 43 GB.

**MiniMax H3** may not be used in the EU, the UK, South Korea or the USA, and neither may the videos it makes. Kaggle's servers could be in one of those places too. Anything you post in public has to say that it's machine-generated. In both workflows, switch on `turbo_mode` to make a video in 8 steps instead of 20.

**Other official workflows** work by their file name from [this list](https://github.com/Comfy-Org/workflow_templates/tree/main/templates), without `.json`. The notebook finds their models by itself. Names that start with `api_` belong to paid services.

**Your own workflows** work too. Save the workflow in ComfyUI, attach the file to the notebook with *Add Input*, and copy its path from the *Input* panel:

```python
WORKFLOWS    = ["/kaggle/input/my-workflows/portrait.json"]
EXTRA_FILES  = [("loras", "https://huggingface.co/some-user/some-lora/resolve/main/style.safetensors")]
CUSTOM_NODES = ["https://github.com/kijai/ComfyUI-KJNodes"]
```

`EXTRA_FILES` is for models that the workflow file doesn't list: first the folder inside ComfyUI's `models`, then the address. `CUSTOM_NODES` is for extra node packs. ComfyUI Manager is included and can install more of them while ComfyUI is open.

If a Kaggle dataset that you attach contains a file with the right name, the notebook uses it instead of downloading it.

## Let it work in the background

`RUN` takes workflow files saved with *Export (API)* in ComfyUI. The notebook runs them one after the other, shows the results and stops. It doesn't open a link, so *Save & Run All* works too: Kaggle does the work while your browser is closed, and keeps the results with the saved version.

## What the notebook adds to ComfyUI

- **A key in the link.** ComfyUI has no login. Without the key, anyone who finds the address could use your session.
- **The second GPU for text encoders.** ComfyUI puts everything on one card, where a new prompt can push the image model out and back in again. In the [first version of this notebook](https://github.com/kayas881/comfyui-kaggle/blob/8b12974f13b9b4aa6bb1baa083e5c78d59285f8b/comfyui_chrono-edit.ipynb), an edit took 49 seconds with the same prompt and 73 with a new one. With Z-Image, a new prompt now costs no extra time.
- **INT8 attention, if it helps.** It's a faster way to do the heaviest calculation. The notebook tries it on the GPU first and uses it only if it's faster there and the results match. On Kaggle's T4 it was 3.9 times as fast as PyTorch's own.
- **A Python of its own**, so nothing clashes with Kaggle's packages.

## How long it takes

Measured on Kaggle on 25 December 2026, with Z-Image Turbo at 1024×1024 and 8 steps:

| | Time |
|---|---|
| Installing ComfyUI | 1 min 24 s |
| Downloading the models, 12 GB | less than 1 min |
| The first picture, including loading the models | 22 to 34 s |
| Another one with the same prompt | 18 s |
| One with a new prompt | 18 s |

![Two pictures of a red panda reading a newspaper in a cafe, and one of a lighthouse at dusk](images/kaggle-results.webp)

*The three pictures from the table.*

Others have measured these on the same GPU:

| | Time |
|---|---|
| Qwen-Image 2.1, not Turbo: a 1024×1024 picture in 25 steps | [about 3 minutes](https://trythenshare.com/posts/qwen-image-kaggle-t4-int8/) |
| MiniMax H3: a 10-second video in 4 steps | [about 31 minutes](https://github.com/cafermutluozkan/free-ai-notebooks/blob/master/notebooks/minimax-h3-fast-video-generator-kaggle-t4x2.ipynb) |

If MiniMax videos are all you want, cafermutluozkan also has [a notebook](https://github.com/cafermutluozkan/free-ai-notebooks/blob/master/notebooks/ultra-fast-minimax-h3-free-ai-video-with-sound-kaggle-t4x2.ipynb) that splits the model over both GPUs. It reports 14 seconds of video in about 3 minutes 20 seconds.

## Kaggle's limits

- **GPU hours:** [30 a week](https://www.kaggle.com/docs/efficient-gpu-usage), sometimes more, and [up to 12 at a time](https://www.kaggle.com/docs/notebooks). An open session uses them up even when nothing is being made, so stop it when you're done.
- **Memory:** 15 GB on each GPU and 30 GB of RAM.
- **Disk:** results can take up 20 GB. The models go to a temporary disk with more room, which is emptied after every session, so the next session downloads them again.
- **Rules:** Kaggle's [acceptable use policy](https://www.kaggle.com/aup) counts activity unrelated to data science and machine learning as abuse of its resources. It doesn't say whether a web page behind a link is fine. `RUN` works without one.

## If something goes wrong

- **"That does not fit":** the models need more disk than there is. Choose fewer workflows.
- **The session restarts, or "ComfyUI stopped" appears:** the 30 GB of RAM probably ran out. Try a smaller workflow, a smaller picture or a shorter video.
- **The link doesn't open:** a new address can take a minute to work. If it stops working later, look under the last cell. The notebook makes a new one by itself.
- **"Open the full link printed by the notebook":** the key is missing. Use the whole link.
- **Nodes are missing:** install them with Manager and restart from there. The link keeps working.
- **A model asks you to accept its licence:** accept it on the model's Hugging Face page, make an access token there, and save it in Kaggle under *Add-ons > Secrets* with the name `HF_TOKEN`.

## Credits

[ComfyUI](https://github.com/Comfy-Org/ComfyUI), its [workflows](https://github.com/Comfy-Org/workflow_templates) and [Manager](https://github.com/Comfy-Org/ComfyUI-Manager) are made by Comfy Org and its contributors. The models have their own licences. The notebook in this repo is under the [MIT licence](LICENSE).

The first version, from December 2025 for ComfyUI 0.6 and ChronoEdit, is [in the history](https://github.com/kayas881/comfyui-kaggle/tree/8b12974f13b9b4aa6bb1baa083e5c78d59285f8b). This one was written and tested with Claude.
