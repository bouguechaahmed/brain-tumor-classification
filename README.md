# Data

The MRI images are **not stored in this repository** (7,200 image files, and the dataset has its own license on Kaggle).

Dataset: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

## Download

1. Create a Kaggle API token (Kaggle > Settings > API > Create New Token) and put `kaggle.json` in `~/.kaggle/`.
2. From the project root:

```bash
kaggle datasets download -d masoudnickparvar/brain-tumor-mri-dataset -p data --unzip
```

Or download the zip manually from the dataset page and extract it in this folder.

## Expected layout

```
data/
├── Training/
│   ├── glioma/        (1,400 images)
│   ├── meningioma/    (1,400 images)
│   ├── notumor/       (1,400 images)
│   └── pituitary/     (1,400 images)
└── Testing/
    ├── glioma/        (400 images)
    ├── meningioma/    (400 images)
    ├── notumor/       (400 images)
    └── pituitary/     (400 images)
```
