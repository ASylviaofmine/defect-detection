# Third-party components

This project is licensed under the MIT licence (see `LICENSE`). The
components below are **not** covered by it.

---

## NEU-DET dataset

The **NEU-DET** dataset (Northeastern University, 1,800 images of steel
surface defects in six classes) is used for training and evaluating the
YOLOv8 detector in this repository.

- **Copyright and distribution belong to the original authors.** The
  dataset is redistributed by them, not by this project.
- It is **git-ignored** here — it is not committed to this repository, and
  it is not part of the MIT-licensed source.
- Obtain it from the upstream source. See
  [`tools/NEU-DET_下载说明.md`](tools/NEU-DET_下载说明.md) for the
  download instructions and the upstream link.

The code in this repository — the training pipeline, the dataset audit
tool, the evaluation harness, the figures and the documentation — is
original work and is MIT-licensed.

---

## Python packages

The project depends on packages under their own licences, including
PyTorch, Ultralytics (YOLOv8), NumPy, pandas, Matplotlib, OpenCV and
Pygame. See `requirements.txt` for the exact versions used.
