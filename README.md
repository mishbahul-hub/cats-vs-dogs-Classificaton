
# 🐾 Cat vs Dog Image Classification — End-to-End Deep Learning Project  

> 🧠 A full-fledged Deep Learning project built using **Convolutional Neural Networks (CNNs)** to classify images of cats and dogs — trained, evaluated.
---

## 🚀 Project Overview  

This project demonstrates the **complete lifecycle of an image classification model** — from **data preprocessing** and **CNN architecture design** to **model evaluation**. 

---

## 🧩 Tech Stack  

| Category | Tools & Libraries |
|-----------|------------------|
| **Language** | Python 3.x |
| **Framework** | TensorFlow / Keras |
| **Libraries** | NumPy, Pandas, Matplotlib |
| **IDE** | google colab, kaagle |
| **Dataset** | Keras Cats vs Dogs (25,000 images) |

---

## 🔄 Project Workflow  

### 1️⃣ Data Loading & Preprocessing  
- Loaded **Cats vs Dogs dataset** from Keras.  
- Resized all images to **64×64×3**.  
- **Normalized** pixel values between 0 and 1.  
- Applied **data augmentation** using `ImageDataGenerator` for better generalization.  

### 2️⃣ Model Architecture (CNN)  
Constructed a custom CNN with:  
- `Conv2D` + `ReLU` layers for **feature extraction**  
- `MaxPooling2D` for **downsampling**  
- `Flatten` + `Dense` layers for **classification**  
- Final **Sigmoid** neuron for **binary output**

### 3️⃣ Model Compilation & Training  
- **Optimizer:** Adam  
- **Loss Function:** Binary Crossentropy  
- **Metric:** Accuracy  
- Trained for multiple epochs on ~20K images.  
- Achieved **>95% validation accuracy**.  

### 4️⃣ Model Evaluation  
- Visualized **accuracy/loss curves**.  
- Generated **confusion matrix** & **classification report**.  
- Saved model as:  
  ```python
  model.save("cat_dog_model.h5")

### 📈 Model Performance 

| Metric | accuracy |
|-----------|------------------|
| **Training Accuracy** | 97% |
| **Validation Accuracy** | 95% |
| **Test Accuracy** | 94% |

### Features:
✅ Upload any .jpg or .png image
✅ Auto preprocessing (resize + normalize)
✅ Instant CNN-based predictions

### 🧠 Key Learnings

- Implemented CNN from scratch for image classification.
- Applied data augmentation and normalization.
- Tuned hyperparameters for improved performance.
- Understood complete end-to-end ML workflow — from idea → model → deployment.

###  🚧 Future Enhancements

- Add Grad-CAM visualization to highlight model’s focus regions.
- Deploy on Streamlit Cloud / Hugging Face Spaces.
- Expand to multi-class classification (more animals).
- Integrate confidence thresholding for uncertain predictions.
- will be deployed soon for availability

  # 👨‍💻 Author

👤 [Mishbahul Al Islam]

Data Scientist | Deep Learning Enthusiast

📧 [mishbahul_ug_24@ee.nits.ac.in]

🔗 LinkedIn: www.linkedin.com/in/mishbahul-al-islam-353375329

🅾 instagram: https://www.instagram.com/mishba.tf/

# 🌟 Acknowledgements

- Keras/TensorFlow for CNN implementation

- Kaagle for dataset availability

- Campusx for guidance on real-world DL projects
