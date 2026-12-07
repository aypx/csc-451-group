This web application was designed to allow users to learn ASL signs and practice them interactively by uploading a photo of a hand gesture to get instant letter predictions and confidence scores across 10 static ASL letters (`A, B, C, D, E, I, K, L, V, Y`).

1. Problem & Intended User
-Problem: Beginners learning American Sign Language lack immediate feedback when practicing their ASL signing skills.
-Intended User: Anyone interested in bettering their ASL signing skills, students and beginners particularly.

2. Data
-Sources: Self-collected image dataset of ~2900 total images captured by team members in varying environments and positions.
-Cleaning: Data was cleaned by removing unreadable/corrupted files; standardized image formats were used.
-Split: Data was randomly split into 70% training, 15% validation, and 15% test images (438 held test images).
-Classes: Images were organized into 10 class folders with each supported letter (`A, B, C, D, E, I, K, L, V, Y`). There were about 280-310 images in each class.
-Licensing: All images were voluntarily captured by team members with consent to participate in this project.

---
## Model Experiments

The following table summarizes our 13 training experiments. We tested different model architectures, image augmentation settings, batch sizes, fine-tuning learning rates, and random seeds.

| # | Date | Experiment | Model | Flip | Batch Size | Fine-Tuning LR | Epochs | Seed | Validation Accuracy |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| 1 | Nov 28 | Initial default settings | ResNet18 | Yes | 32 | 0.0001 | 14 | 0 | 99.27% |
| 2 | Dec 3 | ResNet18 with 12 epochs | ResNet18 | Yes | 32 | 0.0001 | 12 | 0 | 100% |
| 3 | Dec 5 | MLP comparison (image size 64) | MLP | Yes | 32 | 0.0001 | 13 | 0 | 80.82% |
| 4 | Dec 5 | No horizontal flipping | ResNet18 | No | 32 | 0.0001 | 11 | 0 | 100% |
| 5 | Dec 5 | Lower fine-tuning learning rate | ResNet18 | Yes | 32 | 0.00003 | 14 | 0 | 100% |
| 6 | Dec 5 | Lower LR and no flipping | ResNet18 | No | 32 | 0.00003 | 14 | 0 | 100% |
| 7 | Dec 6 | No flipping, default LR | ResNet18 | No | 32 | 0.0001 | 12 | 0 | 100% |
| 8 | Dec 7 | No flipping, default LR | ResNet18 | No | 32 | 0.0001 | 11 | 0 | 100% |
| 9 | Dec 7 | Batch size 16 | ResNet18 | No | 16 | 0.0001 | 11 | 0 | 99.77% |
| 10 | Dec 7 | Higher fine-tuning LR | ResNet18 | No | 16 | 0.00005 | 13 | 0 | 100% |
| 11 | Dec 7 | Random seed 42 | ResNet18 | No | 32 | 0.0001 | 12 | 42 | 100% |
| 12 | Dec 7 | Random seed 3 | ResNet18 | No | 32 | 0.0001 | 12 | 3 | 100% |
| 13 | Dec 7 | Random seed 123 | ResNet18 | No | 32 | 0.0001 | 13 | 123 | 100% |

### Random Seed Results

We also evaluated the model using three different random seeds while keeping the training configuration consistent.

| Random Seed | Validation Accuracy |
|---:|---:|
| 0 | 100% |
| 42 | 100% |
| 3 | 100% |
| 123 | 100% |

The model achieved 100% validation accuracy across all four seed runs.
