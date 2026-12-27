<!-- SECOURSES:START -->
<div align="center">

# nvdiffrast: NVIDIA Differentiable Rendering for Image to 3D

**Fast rasterization for PyTorch by NVIDIA, used by image to 3D models such as TRELLIS 2. SECourses installers include it precompiled for Windows and Linux.**

<a href="https://www.patreon.com/posts/147686623"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="TRELLIS 2 App: Image to 3D Mesh &amp; Texture With UniRig Auto Rigging"></a>
<a href="https://furkangozukara.com/apps/trellis-2-app-image-to-3d-mesh-texture-with-unirig-auto-rigging/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[TRELLIS 2 App: Image to 3D Mesh & Texture With UniRig Auto Rigging](https://www.patreon.com/posts/147686623)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [NVlabs/nvdiffrast](https://github.com/NVlabs/nvdiffrast)

nvdiffrast is an NVIDIA library of rendering operations that gradients can flow through. Image to 3D projects use it to draw meshes and textures on the GPU.

The SECourses TRELLIS 2 app needs it. Building it yourself takes CUDA and C++ build tools, so the installer brings a ready wheel. The one SECourses change in this fork adds missing package metadata to `setup.py`.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><img src="https://img.youtube.com/vi/EhU7Jil9WAk/maxresdefault.jpg" width="100%" alt="Image to 3D Made Easy: TRELLIS Step by Step With One-Click Install and Batch Processing"></a><br><a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><b>Image to 3D Made Easy: TRELLIS Step by Step With One-Click Install and Batch Processing</b></a><br><a href="https://furkangozukara.com/videos/step-by-step-trellis-tutorial-to-generate-amazing-high-quality-3d/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [TRELLIS 2 App: Image to 3D Mesh & Texture With UniRig Auto Rigging](https://furkangozukara.com/apps/trellis-2-app-image-to-3d-mesh-texture-with-unirig-auto-rigging/): Microsoft TRELLIS 2 premium app generates top quality 3D models with mesh and texture from images, with libraries precompiled for RTX 1000 to 5000 series GPUs.
- [Image to 3D Model with Local AI: Pixal3D vs TRELLIS.2 Tested](https://furkangozukara.com/guides/image-to-3d-model-ai-local/): Turn one photo into a 3D model on your own GPU: Pixal3D vs TRELLIS.2 in ComfyUI and our Hi3DGen app, tested with times, VRAM, print fixes and texturing.
- [Image to 3D Generation Apps](https://furkangozukara.com/topics/image-to-3d/): Generate 3D meshes from images: TRELLIS, TRELLIS 2, Hi3DGen, Hunyuan3D, TripoSR, TripoSF and SAM 3D Objects, with installers and tutorials.
- [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/): Fix CUDA and C++ build errors in Python AI apps on Windows: set up Visual Studio, MSVC, CUDA 13.1 and 12.9.1, cuDNN, Python and PATH order the right way.

## 🧩 Related SECourses apps and posts

- **[TRELLIS Image to 3D: 1-Click Installers With Multi-Image Input](https://www.patreon.com/posts/117470976)**: TRELLIS V10 turns one image or 2 to 4 views of an object into a textured GLB mesh, a Gaussian splat PLY and an MP4 turntable preview, with low VRAM presets. ([guide](https://furkangozukara.com/apps/trellis-image-to-3d-1-click-installers-with-multi-image-input/))
- **[SAM 3D Objects Gradio App: 1-Click Image to 3D for Windows & Cloud](https://www.patreon.com/posts/144931360)**: Meta SAM 3D Objects Gradio app reconstructs full 3D shape, texture and layout from one image; a 30 MP image takes under 1 minute on RTX 5090. ([guide](https://furkangozukara.com/apps/sam-3d-objects-gradio-app-1-click-image-to-3d-for-windows-cloud/))
- **[CUDA and C++ Tools Compiling Errors: Windows Fix Guide for AI Apps](https://www.patreon.com/posts/111553210)**: CUDA and C++ build errors in Python AI apps are solved once and for all: set up Visual Studio, CUDA 13.1 and 12.9.1, cuDNN, FFmpeg and TensorRT on Windows. ([guide](https://furkangozukara.com/apps/cuda-and-c-tools-compiling-errors-windows-fix-guide-for-ai-apps/))

## ❓ Questions and answers

**How do I install nvdiffrast on Windows without build errors?**

The [TRELLIS 2 app installer](https://www.patreon.com/posts/147686623) installs a precompiled nvdiffrast wheel, together with the other CUDA libraries the app needs.

**Which SECourses apps use nvdiffrast?**

The TRELLIS 2 app and the [first TRELLIS app](https://www.patreon.com/posts/117470976) both install precompiled wheels of it.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

## Nvdiffrast &ndash; Modular Primitives for High-Performance Differentiable Rendering

![Teaser image](./docs/img/teaser.png)

**Modular Primitives for High-Performance Differentiable Rendering**<br>
Samuli Laine, Janne Hellsten, Tero Karras, Yeongho Seol, Jaakko Lehtinen, Timo Aila<br>
[http://arxiv.org/abs/2011.03277](http://arxiv.org/abs/2011.03277)

Nvdiffrast is a PyTorch library that provides high-performance primitive operations for rasterization-based differentiable rendering.

To install:
```
pip install setuptools wheel ninja
pip install git+https://github.com/NVlabs/nvdiffrast.git --no-build-isolation
```

See &#x261E;&#x261E; [nvdiffrast documentation](https://nvlabs.github.io/nvdiffrast) &#x261C;&#x261C; for more information.

## Licenses

Copyright &copy; 2020&ndash;2025, NVIDIA Corporation. All rights reserved.

This work is made available under the [Nvidia Source Code License](https://github.com/NVlabs/nvdiffrast/blob/main/LICENSE.txt).

For business inquiries, please visit our website and submit the form: [NVIDIA Research Licensing](https://www.nvidia.com/en-us/research/inquiries/)

We do not currently accept outside code contributions in the form of pull requests.

Environment map stored as part of `samples/data/envphong.npz` is derived from a Wave Engine
[sample material](https://github.com/WaveEngine/Samples-2.5/tree/master/Materials/EnvironmentMap/Content/Assets/CubeMap.cubemap)
originally shared under 
[MIT License](https://github.com/WaveEngine/Samples-2.5/blob/master/LICENSE.md).
Mesh and texture stored as part of `samples/data/earth.npz` are derived from
[3D Earth Photorealistic 2K](https://www.turbosquid.com/3d-models/3d-realistic-earth-photorealistic-2k-1279125)
model originally made available under
[TurboSquid 3D Model License](https://blog.turbosquid.com/turbosquid-3d-model-license/#3d-model-license).

## Citation

```
@article{Laine2020diffrast,
  title   = {Modular Primitives for High-Performance Differentiable Rendering},
  author  = {Samuli Laine and Janne Hellsten and Tero Karras and Yeongho Seol and Jaakko Lehtinen and Timo Aila},
  journal = {ACM Transactions on Graphics},
  year    = {2020},
  volume  = {39},
  number  = {6}
}
```
