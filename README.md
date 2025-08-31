# 🌱 Dry Bean Classification Project  

![Beans Logo](https://img.icons8.com/emoji/96/seedling.png)  

---

## 📌 Project Overview  
This project focuses on **classifying different types of dry beans** using **Machine Learning models**.  
We used the **Dry Bean Dataset** from a GitHub repository and applied preprocessing, visualization, and multiple ML algorithms to achieve high accuracy.  

---

## 🛠️ Tools & Libraries Used  

| Logo | Library | Purpose |
|------|---------|---------|
| ![NumPy](https://upload.wikimedia.org/wikipedia/commons/3/31/NumPy_logo_2020.svg) | **NumPy** | Numerical operations |
| ![Pandas](https://upload.wikimedia.org/wikipedia/commons/e/ed/Pandas_logo.svg) | **Pandas** | Data handling & cleaning |
| ![Matplotlib](https://upload.wikimedia.org/wikipedia/commons/8/84/Matplotlib_icon.svg) | **Matplotlib** | Visualization |
| ![Seaborn](https://seaborn.pydata.org/_images/logo-mark-lightbg.svg) | **Seaborn** | Statistical data visualization |
| 🧮 | **Scikit-learn** | Label encoding, model training & evaluation |

---

## 📂 Dataset  
- **Dry Bean Dataset** (Excel file) from GitHub Repo.  
- No missing values.  
- Duplicate rows were removed.  
- Target labels converted to **numerical form** using `LabelEncoder`.  

---

## ⚙️ Workflow  

1. **Read Dataset** using Pandas.  
2. **Check Nulls** → No null values found.  
3. **Drop Duplicates**.  
4. **Convert Categorical to Numeric** using Label Encoding.  
5. **Train-Test Split**.  
6. **Applied Models**:  
   - Logistic Regression (Multinomial)  
   - Decision Tree  

---

## 🔍 Model Experiments & Results  

### 📌 Logistic Regression (default)  
- Solver: `lbfgs`  
- Accuracy: **0.69**  
- Precision: **0.6906**  
- Recall: **0.6906**  
- Confusion Matrix:  
  <img width="649" height="547" alt="19-1" src="https://github.com/user-attachments/assets/cb62243b-1536-4473-8532-664f80817c10" />
  

---

### 📌 Logistic Regression (solver = newton-cg)  
- Accuracy: **0.911**  
- Confusion Matrix:  
  <img width="649" height="547" alt="19-2" src="https://github.com/user-attachments/assets/23bb262a-0cce-4c59-97c7-e52b305016cc" />


---

### 📌 Decision Tree Classifier  
- Accuracy: **0.88**  
- Confusion Matrix:  
  <img width="649" height="547" alt="19-3" src="https://github.com/user-attachments/assets/e8f2815d-2403-44d5-a347-130bda412480" />
 

---

## 📊 Final Comparison  

| Model                  | Accuracy |
|------------------------|----------|
| Logistic Regression    | 0.69     |
| Logistic Regression (newton-cg) | **0.911** |
| Decision Tree          | 0.88     |

---

## 🚀 Conclusion  
- **Changing the solver to `newton-cg`** significantly improved Logistic Regression’s performance.  
- Decision Tree also performed well, but Logistic Regression with the right solver gave the **best accuracy (91.1%)**.  

---

## 💡 Future Improvements  
- Try **Random Forest** and **SVM** for comparison.  
- Perform **Hyperparameter Tuning** for even better accuracy.  
- Visualize **feature importance**.  

---

## 👨‍💻 Author  
Made with ❤️ by **Your Name**  
