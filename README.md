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
time	note	model	image_size	flip	batch_size	lr_head	fine_tune	lr_fine	lr_scratch	epochs_run	seed	baseline_val	best_val_acc
2026-11-28 16:52	first run: default settings	resnet18	224	TRUE	32	0.001	TRUE	0.0001	0.001	14	0	0.1095	0.9927
2026-12-03 17:31	first run: ResNet18 with 12 epochs	resnet18	224	TRUE	32	0.001	TRUE	0.0001	0.001	12	0	0.1027	1
2026-12-05 0:13	first run: Tested an MLP instead of ResNet18; image size 64	mlp	64	TRUE	32	0.001	TRUE	0.0001	0.001	13	0	0.1027	0.8082
2026-12-05 0:44	resnet18: no horizontal flip	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	11	0	0.1027	1
2026-12-05 2:46	resnet18 lower fine tune learning rate to 3e-5	resnet18	224	TRUE	32	0.001	TRUE	3.00E-05	0.001	14	0	0.1027	1
2026-12-05 3:21	resnet18 lower fine tuning lr and unflipped	resnet18	224	FALSE	32	0.001	TRUE	3.00E-05	0.001	14	0	0.1027	1
2026-12-06 17:16	first run: Repeated training without flipping	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	12	0	0.1027	1
2026-12-07 0:02	first run: default settings	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	11	0	0.1027	1
2026-12-07 0:32	Batch size 16 	resnet18	224	FALSE	16	0.001	TRUE	0.0001	0.001	11	0	0.1027	0.9977
2026-12-07 1:03	higher fine tuning learning rate	resnet18	224	FALSE	16	0.001	TRUE	5.00E-05	0.001	13	0	0.1027	1
2026-12-07 3:55	seed value of 42	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	12	42	0.1027	1
2026-12-07 4:36	seed value of 3	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	12	3	0.1027	1
2026-12-07 5:59	seed value of 123	resnet18	224	FALSE	32	0.001	TRUE	0.0001	0.001	13	123	0.1027	1
