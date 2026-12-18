# Hacs498 Final project
# Membership Inference Attack on an Object Detector (Offline LiRA)
This project tests whether you can tell if an image was in a models training set. We train a YOLOv8n detector on part of Pascal VOC, then attack it with the offline LiRA, LiRA compares the target model's confidence on each image with the confidence of 6 reference models that never trained on that image. It follows a similar approach as Lab 1 (Membership Infrence)     

Setup:  
- Target Model : YOLOv8n, trained on VOC Images 
- Reference Models : 6, trained on 500 images each 
- Image size : 320 px
- Epochs : 320 px/ 100

How to Run: 
The notebook runs in Google Colab, you'll need to upload the trained models as well (.zip file provided) 
1. Open the .ipynb file in collab
2. Run the data cells in order (Some cells make take a long time. Training the target and reference models can take hours on Colab. Scoring all the images with the reference models can take some time too.

Limitations : 

Training was slow on Colab, so we limited how much training we did.
The reference models trained on fewer images than the target (500 vs. 1,500).
Only one object per image (the largest) is scored.

Time commitment:

10 minutes using pre-run weights and values

5+ hours running from scratch.

Contributions: Gitika Saravanan, Sarah Bamba, Sarah Bransky

References : 

HACS498 Lab 1: Membership Inference.

Member Inference Attacks From First Principles” paper by Carlini et al.



