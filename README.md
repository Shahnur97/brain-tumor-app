# Brain Tumor Detection App
A Flask web application that classifies brain MRI images into four classes: glioma, meningioma, pituitary tumor and no tumor. It is built on a VGG16 model trained as part of my B.Sc. final year design project at Daffodil International University.
# Features
  > Upload an MRI images and get predicted class</br>
  > VGG16 tranfer learning model, compared against MobileNetV2 and EfficientNetB0</br>
  > Grad-CAM visualizations of model attention</br>

# Result
Per-class results
| Class |	Precision |	Recall |	F1 |
|---|---|---|---|
| Glioma |	1.00 |	0.81 |	0.90 |
| Meningioma	| 0.91 | 0.99 |	0.95 |
| No Tumor |	0.93 |	1.00 |	0.96 |
| Pituitary |	0.98 |	1.00 |	0.99 |

VGG16 had the best overall results, with MobileNetV2 close behind and EfficientNetB0 weaker.

# Screenshots
![Home](screenshots/mri_Interface.png)
![Home](screenshots/mri_no-tumor.png)
![Home](screenshots/mri_pituitary.png)
![Home](screenshots/mri_meningioma.png)
![Home](screenshots/mri_glioma.png)


# Tech Stack
Pyrhon, TensorFlow/Keras, Flask, Google Colab

# Run locally
  1. Clone the repo
  2. Install dependencies: pip install -r requirements.txt
  3. Run python app.py

# Notes
This is an academic prototype for educational purposes and <b>is not a medical device or diagnostic tool</b>

# Author
Mohammad Shah Nur
