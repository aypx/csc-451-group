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
## Experiment Log

| Run ID | What Changed | Key Settings | Best Validation Accuracy | Epochs | Training Time |
|---|---|---|---:|---:|---|
| 1 | Initial default run | ResNet18, flip ON, batch 32, LR 0.0001 | 99.27% | 14 | Not recorded |
| 2 | Reduced training duration | ResNet18, flip ON, batch 32, LR 0.0001 | 100% | 12 | Not recorded |
| 3 | Tested MLP architecture | MLP, image size 64, flip ON, batch 32 | 80.82% | 13 | Not recorded |
| 4 | Disabled horizontal flipping | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 11 | Not recorded |
| 5 | Lowered fine-tuning LR | ResNet18, flip ON, batch 32, LR 0.00003 | 100% | 14 | Not recorded |
| 6 | Combined lower LR and no flipping | ResNet18, flip OFF, batch 32, LR 0.00003 | 100% | 14 | Not recorded |
| 7 | Repeated training without flipping | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 12 | Not recorded |
| 8 | Repeated training without flipping | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 11 | Not recorded |
| 9 | Reduced batch size | ResNet18, flip OFF, batch 16, LR 0.0001 | 99.77% | 11 | Not recorded |
| 10 | Increased fine-tuning LR | ResNet18, flip OFF, batch 16, LR 0.00005 | 100% | 13 | Not recorded |
| 11 | Changed random seed to 42 | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 12 | Not recorded |
| 12 | Changed random seed to 3 | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 12 | Not recorded |
| 13 | Changed random seed to 123 | ResNet18, flip OFF, batch 32, LR 0.0001 | 100% | 13 | Not recorded |


