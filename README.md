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

3. Model
-Architecture: Fine-tuned ResNet18 model pre-trained on ImageNet.
-Parameters: ~11.18M parameters.
-Why ResNet1?: ResNet-18 has convolutional layers that are more suitable for our image processing than our MLP baseline for example, which treats an image as a 1D vector.
  -Transfer learning on a ~2900 image dataset attempts to avoid overfitting by training from scratch.

4. Training
Hardware: We utilized the Google Colab T4 GPU.
Training time: It took about 2-4 minutes per run of the ResNet18 model to train, 14 total epochs.
  1. Phase 1: Frozen backbone from epochs 1-5
  2. Phase 2: Full fine-tuning from epochs 6-14 with a lower fine-tune learning rate, along with an unflipped image set. Images were scaled to 224x224 pixels, with a batch size of 32.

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

6. Results
-Baseline: 80.82% MLP baseline accuracy
-Final ResNet18 model: 99.54% test accuracy.
-When Tested in Streamlit app the model confidently ASL signs of unknown hands.

7. Error Analysis
-Misclassification: On the 438 images test set, 4 were misclassified. The letter L was misclassified twice, with relatively high confidence levels.
-Image analysis: Images captured in quick succession may inflate test accuracy even with variation in backgrounds.
-Streamlit app: Testing in the Streamlit app gave us confidence that the model could correctly identify hand shapes, and wasn’t memorizing the data it was trained on.

8. How to run
git clone <your-repo-url>
cd <your-project-folder>
cd app
python -m streamlit run app.py
-Visit http://localhost:3000
