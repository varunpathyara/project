# 🧴 Skin Care Recommendation System

A Machine Learning-based web application that analyzes your skin type (Dry, Oily, or Normal) and recommends the most suitable skincare products — with direct links to purchase them online.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 🔍 About the Project

Many people struggle to find the right skincare products for their specific skin type. This project solves that problem by using a **Machine Learning classification model** that:

1. Takes user skin-related inputs
2. Classifies the skin type as **Dry**, **Oily**, or **Normal**
3. Recommends the best-suited skincare products
4. Redirects users to a website where they can **purchase the recommended products**

---

## ⚙️ How It Works

```
User Input  →  Skin Type Classification (ML Model)  →  Product Recommendation  →  Buy Link
```

- The model is trained to classify skin types based on input features
- Once classified, a curated list of recommended products is displayed
- Each product includes a direct link to purchase it online

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Data Visualization | Matplotlib, Seaborn |
| Notebook Environment | Jupyter Notebook |

---

## 📁 Project Structure

```
project/
│
├── project sow/
│   └── notebook/
│       └── Untitled.ipynb      # Main Jupyter Notebook
│
├── README.md                   # Project documentation
```

---

## 🚀 Installation & Setup

Follow these steps to run the project locally:

**1. Clone the repository**
```bash
git clone https://github.com/varunpathyara/project.git
cd project
```

**2. Install required libraries**
```bash
pip install pandas numpy scikit-learn tensorflow keras matplotlib seaborn jupyter
```

**3. Launch Jupyter Notebook**
```bash
jupyter notebook
```

**4. Open the notebook**

Navigate to `project sow/notebook/Untitled.ipynb` and run all cells.

---

## 💡 Usage

1. Run all cells in the Jupyter Notebook
2. Enter your skin-related details when prompted
3. The model will classify your skin type as **Dry**, **Oily**, or **Normal**
4. View the recommended skincare products
5. Click the product links to purchase them online

---

## 📊 Results

- The model successfully classifies skin types across 3 categories: **Dry**, **Oily**, and **Normal**
- Personalized product recommendations are generated based on the classification
- Users are redirected to purchase pages for a seamless shopping experience

---

## 🔮 Future Improvements

- Add a web-based UI using Flask or Streamlit
- Include more skin types (Combination, Sensitive)
- Integrate real-time product data from e-commerce APIs
- Add image-based skin analysis using Computer Vision

---

## 👤 Author

**Varun Pathyara**

- GitHub: [@varunpathyara](https://github.com/varunpathyara)
- Email: varunpathyara@gmail.com

---

> ⭐ If you found this project helpful, please give it a star on GitHub!
