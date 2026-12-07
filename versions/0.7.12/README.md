# Vision Inference Studio 0.7.12

**Released:** 2026-12-07 · **Package:** [vision-inference-studio_0.7.12_amd64.deb](https://github.com/avinash064/vision-inference-studio-releases/releases/download/v0.7.12/vision-inference-studio_0.7.12_amd64.deb) (136 MB) · **Platform:** Ubuntu / Debian x86_64 (NVIDIA GPU or CPU)

NVIDIA TAO models now train **natively**, inside the app's own Python runtime. Docker, the NVIDIA Container Toolkit and the TAO SDK are no longer needed. Seventeen TAO model families can be trained, evaluated and registered from **New Training**. AutoML now optimizes each model's own metric. Four TAO task models export to ONNX and run on the Canvas.

> **Package replaced on 2026-12-07.** The first 0.7.12 package (SHA-256 `e2493bc8…`) did not install the `onnx` Python package in the private runtime, so TAO ONNX export failed with `No module named 'onnx'`. DeepStream export validates ONNX the same way and was most likely affected too. The package on this page fixes that. If you installed the first package, either reinstall with the package below (`sudo apt install --reinstall ./vision-inference-studio_0.7.12_amd64.deb`; the installer updates the private runtime, or the app offers the update when it starts), or add the package to the app's Python yourself: `$PY -m pip install onnx==1.17.0` (see [Set up native TAO](#set-up-native-tao-one-time) for how to find `$PY`). A Python environment you chose yourself that already has `onnx` was not affected.

This release continues the Linux line (0.7.11). It is not a macOS build and doesn't include the macOS changes of [0.7.10](../0.7.10/README.md); macOS users stay on 0.7.10.

> **How far the TAO features are tested.** Every family below has trained, been registered and, where NVIDIA provides an evaluation, been evaluated, from start to finish. These runs used small synthetic datasets. They prove that the pipeline runs end to end, not that the models learn well, and no family's accuracy has been measured on a real dataset. Treat TAO training in 0.7.12 as a preview, and judge results on your own validation data.

## What's new

### Native NVIDIA TAO training, without Docker

From 0.7.6 to 0.7.11, TAO training ran in NVIDIA's Docker containers and covered only DINO and RT-DETR. It needed Docker, the NVIDIA Container Toolkit, an NGC key and about 45 GB of container images.

0.7.12 includes NVIDIA's TAO 7.3 PyTorch source code, pinned file by file with SHA-256 checksums, and checks it before every run. Training runs in a separate worker process that uses the app's own Python runtime. Stopping a run, logs, per-epoch charts and **Register Best Model** work as they do for YOLO or RF-DETR.

To start a run, open **New Training**, choose **NVIDIA TAO · Native Python**, then a model family and a dataset snapshot. The app converts your COCO labels into the format each family needs, such as ODVG for the Grounding families, COCO panoptic for OneFormer, ICDAR-2015 files for OCDNet, and word or object crops for OCRNet and ML-Recog. The split and the conversion are recorded with the run.

| Task | Families | Labels used | Evaluation (NVIDIA's own) |
|---|---|---|---|
| Object detection | DINO, RT-DETR, Deformable DETR, Co-DETR | COCO boxes | COCO mAP |
| Open-vocabulary detection | Grounding DINO | COCO boxes, converted to ODVG | COCO mAP |
| Instance segmentation | Mask2Former | COCO polygons | mask AP |
| Open-vocabulary instance segmentation | Mask Grounding DINO | COCO polygons, converted to ODVG with masks | box and mask AP |
| Semantic segmentation | SegFormer | COCO polygons, rendered to label maps | mIoU, pixel accuracy, mean F1 |
| Panoptic segmentation | OneFormer | COCO polygons, converted to COCO panoptic | PQ, SQ, RQ |
| Image classification | Classification (ConvNeXt V2) | class labels | top-1 accuracy |
| Text detection | OCDNet | text polygons, written as ICDAR-2015 files | hmean, precision, recall |
| Text recognition | OCRNet | word boxes with their text, cropped | word accuracy |
| Object recognition | ML-Recog | COCO boxes, cropped per class | precision at rank 1, mAP@R, MRR |
| Mask auto-labeling | MAL | COCO boxes, with polygons for validation | mask IoU |
| Self-supervised pretraining | FCMAE, NVDINOv2, DINOv3 | unlabeled images | reconstruction loss (FCMAE); NVIDIA provides none for NVDINOv2 and DINOv3 |

Further details:

- **Pretrained encoders.** An FCMAE encoder registered in Studio can start a ConvNeXt V2 classification run. The app checks every backbone weight's name, shape and type before training.
- **Text encoders and tokenizers.** Some families need extra models besides their own checkpoint: Grounding DINO and Mask Grounding DINO use BERT, and OneFormer uses a CLIP tokenizer. These are pinned by revision and checksum, downloaded once, verified and shared between runs. A run stops before it starts if one is missing, and the message gives the command that provisions it.
- **Disk use.** TAO checkpoints are large; a Mask2Former checkpoint is about 570 MB. Copies staged for a job are deleted when the job ends, and the registered checkpoint is kept.
- **Docker path.** The Docker-based path from 0.7.6 (**NVIDIA TAO · Local Docker**) is still available for DINO and RT-DETR.

### Set up native TAO (one time)

Native TAO needs a few extra Python packages and, for some families, a compiled operator. The app does not install them by default. Run the setup script once with the Python the app uses:

```bash
# The app's Python: the path in this file if it exists ...
cat ~/.config/vision-inference-studio/python-runtime
# ... otherwise the private runtime: ~/.local/share/vision-inference-studio/runtime/venv/bin/python
PY=/path/to/that/python

$PY /usr/lib/vision-inference-studio/resources/packaging/runtime/provision_tao.py \
  --workspace ~/.local/share/vision-inference-studio/workspace/training \
  --profile fcmae
```

| Profile | What it adds | Needed for |
|---|---|---|
| `fcmae` (default) | The shared TAO package set (about 0.6 GB, pinned versions). Every profile installs it if it is missing. | Every native family |
| `deformable-detr` | Builds NVIDIA's multi-scale deformable-attention operator for your PyTorch. Needs `--cuda-home` pointing at a CUDA toolkit that matches your PyTorch build (for example `/usr/local/cuda-12.1`). | DINO, RT-DETR, Deformable DETR, Co-DETR, Mask2Former, OneFormer |
| `grounding-dino` | The same operator (also needs `--cuda-home`) plus the pinned BERT text encoder. | Grounding DINO, Mask Grounding DINO |
| `oneformer` | The pinned CLIP tokenizer. Run `deformable-detr` as well. | OneFormer |

The script checks that every family it set up can be imported, without contacting the internet. You can run it again safely: anything already installed and verified is reused.

### AutoML optimizes each task's own metric

An AutoML study on a TAO family now optimizes the metric that family reports. For example, a SegFormer study maximizes mIoU and an OCDNet study maximizes hmean. The study page offers only those metrics. A study is refused, with the reason, if it asks for a metric the family doesn't report, the wrong direction, or a family that can't be studied: MAL has no searchable settings, and NVDINOv2 and DINOv3 report no held-out metric.

| Task | Families | Objective (alternatives) |
|---|---|---|
| Detection | DINO, RT-DETR, Deformable DETR, Co-DETR, Grounding DINO | mAP50-95 (mAP50) |
| Instance segmentation | Mask2Former | mask mAP50-95 (mask mAP50) |
| Open-vocabulary instance segmentation | Mask Grounding DINO | mask mAP50-95 (mask mAP50, box mAP50-95, box mAP50) |
| Semantic segmentation | SegFormer | mIoU (pixel accuracy, mean F1) |
| Panoptic segmentation | OneFormer | PQ (SQ, RQ) |
| Classification | Classification | top-1 accuracy |
| Self-supervised pretraining | FCMAE | validation reconstruction loss, minimized |
| Text detection | OCDNet | hmean (precision, recall) |
| Text recognition | OCRNet | word accuracy |
| Object recognition | ML-Recog | precision at rank 1 (mAP@R, MRR) |

The search covers the learning rate, weight decay and batch size, under each family's own setting names. Bayesian, Hyperband and ASHA are tested. NVIDIA's other search algorithms are included but not tested.

### TAO task models in ONNX and on the Canvas

Four TAO families export to ONNX. Each export is checked against NVIDIA's own PyTorch model on the task's real output: label maps, text, embeddings or instance masks. A bounding-box comparison would not fit these tasks. An export that fails the check is not registered.

| Family | Canvas result | Export check | Canvas check |
|---|---|---|---|
| SegFormer | Semantic segmentation mask | At least 99.9% of pixels must get the same class as in NVIDIA's model. | Reproduced NVIDIA's own evaluation. |
| OCRNet | Recognized text | The decoded text must be identical, with character probabilities within 0.001. | Read the same text as NVIDIA's model on every test crop. |
| ML-Recog | Embedding tensor | Each embedding must have a cosine similarity of at least 0.9999 with NVIDIA's. | Reproduced NVIDIA's retrieval evaluation exactly. |
| Mask2Former | Instance masks with class and score | Instances are matched as sets: same class, masks agreeing on at least 99.9% of pixels, scores within 0.001. All 40 test instances matched. | The image is prepared exactly as NVIDIA's TAO Deploy prepares it, with an identical input tensor. Masks were not compared on real images; see Known limitations. |

After **Register Best Model**, click **TAO export → ONNX** on the run. When the check passes, the run shows that the output contract matched NVIDIA's PyTorch model, and the ONNX model appears on the Canvas as **NVIDIA TAO SegFormer (ONNX)**, **NVIDIA TAO OCRNet word recognition (ONNX)**, **NVIDIA TAO ML-Recog embedding (ONNX)** or **NVIDIA TAO Mask2Former instance segmentation (ONNX)**. Mask2Former is exported for the CPU path, so it runs in ONNX Runtime without NVIDIA's TensorRT-only plugin.

### TensorRT engines for TAO exports

In **Export History → TAO TensorRT engines**, choose a validated TAO ONNX export to build a TensorRT engine. The app records the TensorRT version and the GPU the engine was built for, and makes the engine available only after its outputs pass validation. RT-DETR in FP32 is tested.

### Installer and runtime

- **Storage check before setup.** Before it creates or updates the private Python runtime, setup checks the following:
  - free space for the PyTorch build: about 5 GiB for CPU, 10 GiB for CUDA, and about 2 GiB when updating an existing runtime in place;
  - temporary space for unpacking (4 GiB);
  - that the disk supports symbolic links (exFAT and FAT don't);
  - that the disk allows running programs.

  If a check fails, setup stops with exit code 8 and nothing is installed. To put the runtime on another disk, set `VIS_RUNTIME_ROOT`.
- **New Python packages:** onnx 1.17.0, which validates TAO and DeepStream ONNX exports. scikit-learn 1.8.0, with joblib and threadpoolctl, for AutoML and ML-Recog. omegaconf 2.3.0 and antlr4-python3-runtime 4.9.3 are bundled with the package as checksum-pinned files and installed without downloading.

## Install or upgrade

```bash
sha256sum vision-inference-studio_0.7.12_amd64.deb
# 4ac8b6cecc024005553bb713c1f062aa1c0e5573dbc70b64aa1b3d57b62854a7
sudo apt install ./vision-inference-studio_0.7.12_amd64.deb
```

- **Python environment you chose yourself:** used as-is. If it lacks a new package, the app lists it. Install the missing packages in that environment, for example `pip install scikit-learn==1.8.0 omegaconf==2.3.0 onnx==1.17.0`.
- **Private runtime:** checked and updated in place with the new packages. This needs about 2 GiB of free space and an internet connection.

Your data and settings are kept. Native TAO is optional: if you don't run the setup script above, everything else works as in 0.7.11.

## Requirements

Same as [0.7.9](../0.7.9/README.md#requirements). For native TAO training, you also need:

- an NVIDIA GPU with a CUDA build of PyTorch (tested on a 6 GB RTX 4050 Laptop GPU; larger models and inputs need more memory);
- Python 3.12 on Linux x86_64 (the bundled runtime is);
- about 0.6 GB for the TAO packages, plus space for checkpoints (several hundred MB per run for the larger families);
- a CUDA toolkit matching your PyTorch build, only for the families that need the deformable-attention operator (see the profile table).

## Tested

- **Automated tests:** backend 539 passed, 9 skipped. Frontend type check and production build passed.
- **This package, installed with its own private runtime on an RTX 4050 Laptop GPU** (driver 580; empty home folder, no other Python environment used):
  - the runtime update installed the new packages with no failures, and every native TAO family imported (OneFormer is skipped until its tokenizer is set up);
  - SegFormer, OCRNet and ML-Recog trained, registered and evaluated from the installed app;
  - their ONNX exports passed the checks against NVIDIA's own model and opened on the Canvas;
  - the app's backend listed the four TAO ONNX model types and ran Image → YOLO → Detection Preview on the GPU and Image → TAO SegFormer (ONNX) → Segmentation Preview.
- **Clean install, CPU and GPU:** passed on an earlier 0.7.12 build with the same installer and Python requirements. The test used an empty home folder and a cleared download cache. The private CUDA 12.1 runtime built from scratch and ran Image → YOLO → Detection Preview on the GPU.
- **TAO training from the installed app:** seven families trained from an earlier 0.7.12 build: FCMAE, SegFormer, MAL, ML-Recog, DINOv3, OCRNet and OCDNet. MAL, ML-Recog, OCRNet and OCDNet were also evaluated. A SegFormer AutoML study maximized mIoU from the installed app.
- **TAO training from source:** all 17 families trained, registered and, where NVIDIA provides it, evaluated, on the same GPU, on small synthetic datasets.
- **Package checks:** version 0.7.12 throughout, no macOS files, no credentials and no model weights.
- **Not tested:**
  - TAO accuracy on real datasets;
  - RTX 50-series GPUs and GPUs other than the RTX 4050;
  - native TAO on a computer without an NVIDIA GPU;
  - macOS (this is a Linux package).

## Known limitations

- **Not accuracy-tested.** TAO training is tested for execution only (see above). Short runs on tiny datasets gave scores of 0.0 for several families; this shows that the metric is collected, not that the model is good or bad. Resuming a TAO run from a checkpoint is not tested.
- **Mask2Former on the Canvas.** The test model, trained for one epoch, predicted no masks on real images, so Canvas masks on real images have not yet been compared with NVIDIA's. The export check itself passed on non-empty masks. If you exported Mask2Former with a pre-release 0.7.12 build, export it again: the Canvas refuses older exports with a message.
- **ONNX export and Canvas** are available only for SegFormer, OCRNet, ML-Recog and Mask2Former among the new families, plus the detection families from earlier releases. OneFormer, Mask Grounding DINO and Grounding DINO train and evaluate but don't export yet. OCDNet export is blocked: NVIDIA's exporter needs a TensorRT-only operator.
- **TensorRT** engines are tested for RT-DETR FP32 only. FP16 and INT8 are not tested, and the four task families above have no TensorRT path yet.
- **OCDNet evaluation** runs in PyTorch; NVIDIA's TensorRT evaluation path is not available.
- **Mask2Former** supports instance segmentation only; panoptic and semantic modes are not integrated.
- Everything else as in [0.7.6](../0.7.6/README.md#known-limitations).
