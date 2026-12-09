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
-Why ResNet18?: ResNet-18 has convolutional layers that are more suitable for our image processing than our MLP baseline for example, which treats an image as a 1D vector.
  -Transfer learning on a ~2900-image dataset attempts to avoid overfitting by training from scratch.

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
-Majority-class baseline: 10.5% test/validation accuracy
-Baseline: 80.82% MLP baseline validation accuracy
-Final ResNet18 model: 99.09% test accuracy.
-Seed Stability (Seeds 42, 3, 123): 100.0% mean validation accuracy (SD: +-0.0%).
-When tested in the Streamlit app, the model confidently classifies ASL signs of unknown hands.

<img width="725" height="678" alt="ASL Letter Recognition" src="https://github.com/user-attachments/assets/d5b3670d-9c18-42c0-ac87-c54567ab7af9" />
<img width="551" height="386" alt="Screenshot 2026-12-08 224639" src="https://github.com/user-attachments/assets/5157e1f1-34a0-4eb0-a2ad-0d520ba52e48" />
<img width="1800" height="600" alt="learning_curves (2)" src="https://github.com/user-attachments/assets/40d3edec-d192-42cb-9a65-0c4bc1ba8b59" />


8. Error Analysis
-Misclassification: On the 438-image test set, 4 were misclassified. The letter L was misclassified twice, with relatively high confidence levels of 76% and 55%, respectively. The other two misclassifications were for the letters B and V.
-Image analysis: Images captured in quick succession may inflate test accuracy even with variation in backgrounds.
-Streamlit app: Testing in the Streamlit app gave us confidence that the model could correctly identify hand shapes and wasn’t memorizing the data it was trained on.

9. How to run
git clone <your-repo-url>
cd <your-project-folder>
cd app
python -m streamlit run app.py
-Visit http://localhost:3000 to run locally
-Or, visit https://asl-app-830111971344.us-east4.run.app/ to view the deployed Streamlit app

10. Team Contributions
Kerri-Ann: Model design and documentation
Ayden: Model tuning, app design
Kieran: Larger data collection and management 

11. AI Tools
-Data collection, training, evaluation, and app testing were performed by hand. Gemini was utilized in troubleshooting errors when attempting to run the Streamlit app locally for the first time.
