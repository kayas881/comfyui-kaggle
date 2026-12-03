# ComfyUI on Kaggle

I set up [this Kaggle notebook](comfyui_chrono-edit.ipynb) to try an image-editing workflow on a T4. It installs upstream [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager), redirects files to temporary storage, and opens the interface through Pinggy. Other workflows may require different nodes, models and more VRAM.

## 🚀 Quick Start

1. Upload the notebook to Kaggle
2. Enable GPU: **Settings → Accelerator → GPU T4 x2**
3. Enable Internet: **Settings → Internet → On**
4. Run all cells
5. Open the Pinggy URL printed by the final launch cell. The tunnel gives access to that running interface. Use sample inputs you are comfortable sharing with the session.

## 📦 What's Included

This notebook provides:
- ✅ Full ComfyUI installation with Manager
- ✅ Storage optimization (uses `/tmp` for large files)
- ✅ Public URL via Pinggy tunnel (no ngrok needed)
- A model-download cell you can adapt to a workflow’s requirements

## 🎯 Using Your Own Workflows

### Default Setup (Wan 2.1 Chrono Edit)
The download cell targets a Wan 2.1 Chrono Edit example. When switching workflows, check the model files, node requirements and memory budget together.

### Customizing Models (Cell 4)

**Cell 4** is where model downloads happen. Here's how to modify it for your workflow:

#### 1. Identify Your Model Requirements
First, check what models your ComfyUI workflow needs. Common model types:
- `diffusion_models/` - Main models (SD1.5, SDXL, Flux, etc.)
- `text_encoders/` - CLIP, T5, etc.
- `vae/` - VAE models
- `loras/` - LoRA files
- `clip_vision/` - CLIP vision models
- `controlnet/` - ControlNet models
- `upscale_models/` - Upscalers (ESRGAN, etc.)

#### 2. Find Model URLs on Hugging Face
Most models are hosted on Hugging Face. Get direct download links:
```
https://huggingface.co/[org]/[repo]/resolve/main/[file].safetensors
```

#### 3. Modify Cell 4
Replace the `downloads` list with your models:

```python
# Example: SDXL Workflow
downloads = [
    # SDXL Base Model
    ("https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors",
     f"{DIRS['diffusion_models']}/sd_xl_base_1.0.safetensors"),
    
    # SDXL VAE
    ("https://huggingface.co/stabilityai/sdxl-vae/resolve/main/sdxl_vae.safetensors",
     f"{DIRS['vae']}/sdxl_vae.safetensors"),
    
    # Your favorite LoRA
    ("https://huggingface.co/your-org/your-lora/resolve/main/lora.safetensors",
     f"{DIRS['loras']}/your_lora.safetensors"),
]
```

#### 4. Add More Directories If Needed
If your workflow needs controlnet or upscale models:

```python
DIRS = {
    "text_encoders": f"{BASE}/text_encoders",
    "clip_vision": f"{BASE}/clip_vision",
    "loras": f"{BASE}/loras",
    "diffusion_models": f"{BASE}/diffusion_models",
    "vae": f"{BASE}/vae",
    "controlnet": f"{BASE}/controlnet",      # Add this
    "upscale_models": f"{BASE}/upscale_models",  # Add this
}
```

Then add downloads for those directories:

```python
downloads = [
    # ... your other models ...
    
    # ControlNet
    ("https://huggingface.co/lllyasviel/ControlNet-v1-1/resolve/main/control_v11p_sd15_canny.pth",
     f"{DIRS['controlnet']}/control_v11p_sd15_canny.pth"),
    
    # Upscaler
    ("https://huggingface.co/ai-forever/Real-ESRGAN/resolve/main/RealESRGAN_x4.pth",
     f"{DIRS['upscale_models']}/RealESRGAN_x4.pth"),
]
```

## 💾 Storage Notes

- The storage cell redirects `models/`, `input/`, and `output/` to temporary storage under `/tmp`.
- It can replace directories at those paths while creating links. Use a fresh notebook session or save any existing files before running the storage cell.
- Save workflows, inputs and outputs before the session ends. Space, GPU availability and download behavior depend on the runtime.

## 🔧 Troubleshooting

### "Out of VRAM" errors
- Try a smaller workflow or checkpoint and reduce the image size. The launch cell does not set `--lowvram` by default.

### Models not loading
- Check the Hugging Face URL is correct
- Ensure the file path in Cell 4 matches the model type
- Look at ComfyUI console output for missing files

### Pinggy URL expires
- Pinggy free tier gives you a new URL each session
- URL changes every time you restart the notebook
- For permanent URLs, consider ngrok or paid Pinggy

## 📝 Tips

- **Save your workflow**: Download your workflow JSON before closing Kaggle
- **Upload images**: Use the ComfyUI upload button to add input images
- **Download outputs**: Generated images are in the output folder
- **Session limits**: Check the current quota and runtime settings in Kaggle.

## 🆘 Need Help?

1. Check ComfyUI Manager for missing nodes
2. Review the console output for error messages  
3. Verify your model downloads completed (check file sizes)
4. Make sure your workflow is compatible with the models you downloaded

---

**Note**: This notebook uses Pinggy for tunneling (no account required). The free tier provides temporary URLs. For production use, consider setting up your own tunnel solution.
