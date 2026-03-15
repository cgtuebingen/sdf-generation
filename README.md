# Signed Distance Fields Generation from Polygon Meshes
---
## Project Description
In this repository, we provide a Blender API, to first pre-process polygon meshes to make them watertight.
We then calculate signed distance fields from the watertight meshes using a point-to-triangle approach as a multi-threaded cpu-based in C++ that can be used as a python package.
We then provide python scripts, to generate LMDB dataset format for Shapenet and ABC dataset compatible with the work from [POC-SLT: Partial Object Completion with SDF Latent Transformers](https://github.com/cgtuebingen/poc-slt)



## Project Progress
source is coming soon.

## Project Structure

```bash
├── data/
├── docs/
├── src/
├── requirements.txt
└── README.md
```

## Citation

If you use this work, please cite it as:

```bibtex
@article{Zakeri2025POC,
  author  = {Zakeri, Faezeh and Braun, Raphael and Ruppert, Lukas and Lensch, Hendrik P.A.},
  title   = {POC-SLT: Partial Object Completion with SDF Latent Transformers},
  journal = {Proceedings of the Conference on Robots and Vision},
  year    = {2025},
  month   = {May 27},
  note    = {https://crv.pubpub.org/pub/yanc7d1w}
}

