# Dataset

The image dataset is intentionally not included in this repository because of its size and dataset licensing/redistribution considerations.

## Expected directory structure

Place the dataset under `data/Project_Dataset/` and organize images into class-specific folders, as required by `torchvision.datasets.ImageFolder`.

Example:

```text
data/
└── Project_Dataset/
    ├── train/
    │   ├── american_football/
    │   ├── baseball/
    │   ├── basketball/
    │   └── ...
    ├── test/
    │   ├── american_football/
    │   ├── baseball/
    │   ├── basketball/
    │   └── ...
    └── final_test/
        ├── american_football/
        ├── baseball/
        ├── basketball/
        └── ...
```

Use the exact class folder names and split structure from the original dataset. `final_test` is used in some notebook evaluation sections and may be optional if you only run the train/test experiments.

After downloading or preparing the dataset, make sure the path in the notebook matches its location.
