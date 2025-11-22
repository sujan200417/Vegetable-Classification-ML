🍅 Vegetable Classification Using CNN

A machine learning project that classifies different vegetables using a Convolutional Neural Network (CNN). The goal of this project is to automate image-based vegetable identification using deep learning techniques.

📌 Project Overview

This project uses a CNN model trained on a dataset containing images of multiple vegetables such as Tomato, Potato, Brinjal, Carrot, and more. The model learns features using image augmentation, convolution layers, and softmax classification.

📁 Repository Structure
Vegetable-Classification-ML/
│
├── notebooks/
│   ├── vegitable_classification.ipynb
│   ├── test.ipynb
│   └── Test2.ipynb
│
├── model/
│   ├── model_name.h5
│   └── model_10_epochs.keras
│
├── requirements.txt
├── inference.py
└── README.md

🧠 Model Details

Model Type: Convolutional Neural Network (CNN)

Framework: TensorFlow / Keras

Loss Function: Categorical Crossentropy

Optimizer: Adam

Input Size: 224 × 224 × 3

Output: 15 Vegetable Classes

🚀 How to Run the Project
1) Clone the repository
git clone https://github.com/your-username/Vegetable-Classification-ML.git
cd Vegetable-Classification-ML

2) Install dependencies
pip install -r requirements.txt

3) Run prediction
python inference.py --image path_to_image.jpg

🖼️ Vegetable Classes Included

Bean

Bitter Gourd

Bottle Gourd

Brinjal

Broccoli

Cabbage

Capsicum

Carrot

Cauliflower

Cucumber

Papaya

Potato

Pumpkin

Radish

Tomato

📊 Results

Training accuracy: 94%

Validation accuracy: 93%
(Add exact values from your notebook if needed)

🔮 Future Improvements

Deploy model as API or web app

Add mobile-friendly UI

Extend dataset with more vegetables

Improve accuracy with Transfer Learning

👤 Author

Sai Sujan
Machine Learning Enthusiast
📧 Email: saisujan1712@gmail.com