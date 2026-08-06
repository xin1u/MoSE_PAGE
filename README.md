<div align="center">

# 🧵 MoSE — Project Page

### Expert Weaving: Marrying Masked Auto-Regressive and Diffusion Models for Unified Image Restoration

<a href="https://xin1u.github.io/MoSE_PAGE/"><img src="https://img.shields.io/badge/Project-Page-Green"></a> &nbsp;
<a href="http://creativecommons.org/licenses/by-sa/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg"></a>

**🌐 Live page: [xin1u.github.io/MoSE_PAGE](https://xin1u.github.io/MoSE_PAGE/)**

</div>

---

This repository hosts the **project page** for **MoSE (Mixture-of-Synergy-Experts)**,
an all-in-one image restoration framework that weaves perception-oriented
**Masked Auto-Regressive (MAR)** and **Diffusion** generative experts together with a
fidelity-oriented backbone, orchestrated by a **DINOv3-guided semantic-aware router**.

The page is a single self-contained `index.html` (Tailwind CSS + vanilla JS, no build
step) featuring:

- 🎚️ **Stream It: Before ↔ After** — pick any of the 11 degradation types and drag
  the divider to wipe between the degraded input and the MoSE restoration, with
  per-image PSNR gains.
- 🖼️ **Gallery** — all 11 task pairs (dehazing, deraining, denoising, motion/Gaussian
  deblurring, low-light, JPEG artifacts, shadow, snow, raindrop, face inpainting),
  each tile individually draggable.
- 📊 **Benchmark table** — AIO-3 / AIO-5 / AIO-10 / CDD11 averages.
- 🌙 Dark mode, abstract, key contributions, and BibTeX.

```
MoSE_PAGE/
├── index.html      # the entire page (self-contained)
└── assets/         # degraded-input / MoSE-output image pairs (11 tasks)
```

All showcased results come from a **single all-in-one model** — no per-task
fine-tuning. Inputs are real validation samples; outputs are raw MoSE predictions
without input ensembling.

## 🖥️ Run Locally

No build step — just serve the folder:

```bash
git clone https://github.com/xin1u/MoSE_PAGE.git
cd MoSE_PAGE
python -m http.server 8000
# open http://localhost:8000
```

## 📜 Citation

```bibtex
@inproceedings{lu2026mose,
  title={Expert Weaving: Marrying Masked Auto-Regressive and Diffusion Models for Unified Image Restoration},
  author={Lu, Xin and Huang, Jie and Xiao, Jie and Li, Dong and Fu, Xueyang},
  booktitle={European Conference on Computer Vision (ECCV)},
  year={2026}
}
```

## 📄 License

The website content is licensed under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).
Layout inspired by the academic project-page ecosystem
(e.g. [Nerfies](https://nerfies.github.io/)).

---

<div align="center">

Please feel free to contact us if there is any question
(<a href="mailto:luxion@mail.ustc.edu.cn">luxion@mail.ustc.edu.cn</a>).

</div>
