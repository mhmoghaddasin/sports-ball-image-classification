# Sports Ball Image Classification with Deep Learning

A Computer Vision project exploring transfer learning and fine-tuning for classifying images of 15 types of sports balls. The notebook compares several pretrained CNN architectures and evaluates their performance on the original test set and a separate set of unseen images.

## Project highlights

- Image classification across 15 sports-ball classes
- Transfer learning with pretrained CNN architectures
- Comparison of frozen feature extractors and partial fine-tuning
- Image preprocessing and augmentation
- Train/validation/test workflow
- Evaluation using accuracy, classification reports, confusion matrices, and visual prediction examples
- Evaluation on an additional unseen image set to examine generalization and domain shift

## Models explored

- ResNet18
- ResNet50
- EfficientNetB0
- EfficientNetB2
- VGG16

The experiments include models trained with frozen backbones and selected fine-tuning configurations.

## Repository structure

```text
sports-ball-image-classification/
├── notebooks/
│   └── sports_ball_classification.ipynb
├── data/
│   └── README.md
├── docs/
│   ├── team_report.pdf
│   └── management_report.pdf
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

The image dataset is **not included** in this repository because it is large.

Prepare the data locally under `data/Project_Dataset/`. The notebook uses `torchvision.datasets.ImageFolder`, so images should be arranged in class-specific folders. See [`data/README.md`](data/README.md) for the expected structure.

Do not commit the dataset, model weights, checkpoints, or generated training outputs. The `.gitignore` file excludes these items.

## Environment setup

Python 3.10 or 3.11 is a reasonable starting point. Install the packages with:

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Then install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For GPU training, install the PyTorch and torchvision builds appropriate for your CUDA setup using the official PyTorch installation instructions. The notebook automatically selects CUDA when available and otherwise runs on CPU, though training may be much slower on CPU.

## Run the notebook

From the repository root:

```bash
jupyter lab
```

Open `notebooks/sports_ball_classification.ipynb` and run the cells in order. Check the dataset paths and available GPU memory before starting training. Several experiments involve long training runs.

## Reported experimental results

The submitted project report summarizes these results:

| Model | Original test accuracy | New / unseen test accuracy |
|---|---:|---:|
| EfficientNetB0, fine-tuned 4 layers | 87.13% | 75.63% |
| EfficientNetB0, fine-tuned 5 layers | 88.59% | 75.63% |
| EfficientNetB0, frozen backbone | 77.46% | 63.03% |
| EfficientNetB2, frozen backbone | 82.30% | 68.91% |
| ResNet18, frozen backbone | 85.00% | 71.43% |
| ResNet50, frozen backbone | 87.00% | 80.67% |
| ResNet50, fine-tuned | 92.00% | 77.31% |
| VGG16, frozen backbone | 75.94% | 54.24% |

These are results reported in the project materials, not a promise that a fresh run will reproduce them exactly. Differences can arise from dataset versions, random seeds, environment, and training settings.

## Key observation

Performance on the additional unseen image set is lower for most models than on the original test set. This suggests a generalization challenge and possible domain shift between the training/test images and images collected under different real-world conditions.

## Project reports

- [Team report](docs/team_report.pdf)
- [Management report](docs/management_report.pdf)

## Future improvements

- Add more diverse real-world training images
- Improve augmentation and class balance
- Tune fine-tuning depth and hyperparameters
- Compare ensemble approaches
- Investigate difficult classes using confusion matrices

## Disclaimer

This repository is intended as an educational and portfolio project. Check the dataset's license and terms before downloading, using, or redistributing it.
