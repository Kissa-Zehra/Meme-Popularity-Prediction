# 😂 Meme Popularity Prediction (Machine Learning Project)

This project predicts whether a meme will become **popular or not** based on its features such as humor type, format, visual elements, and platform information.  
It applies **machine learning classification techniques** to analyze and forecast meme virality trends.

---

## 📂 Dataset

The dataset contains meme information with columns such as:

- `Humor_Type` → Category of humor (e.g., satire, pun, sarcasm)  
- `Format` → Meme format (e.g., image, GIF, video)  
- `OP_Platform` → Platform where the meme was first posted  
- `Song` → Background audio if applicable  
- `Visual_Features` → Visual attributes (colors, text, faces, etc.)  
- `Is_Popular` → 1 if the meme is popular, 0 otherwise  
- `Description` → Short text description of the meme  

You can use your dataset in `.xlsx` or `.csv` format.

---

## 🛠️ Tech Stack

- Python 3  
- Pandas, NumPy → Data preprocessing  
- Matplotlib, Seaborn → Visualization  
- Scikit-learn → Classification models  

---

## ⚡ Project Workflow

1. **Import Libraries and Load Dataset**  
2. **Exploratory Data Analysis (EDA)**  
   - Check class distribution of `Is_Popular`  
   - Visualize correlations and trends  
3. **Feature Encoding and Preprocessing**  
   - Handle categorical columns (One-Hot Encoding / Label Encoding)  
4. **Train-Test Split**  
5. **Model Training**  
   - Logistic Regression  
   - Random Forest Classifier  
   - Evaluate with Accuracy, Precision, Recall  
6. **Prediction**  
   - Predict popularity of new meme samples  
7. **Visualization**  
   - Plot class distributions and model performance metrics  

---

## 📊 Example Output
```
Accuracy: 0.88
Confusion Matrix:
[[120 10]
[ 18 95]]
```


---

## 🧪 Predicting a New Meme

```python
# Example input for a new meme
sample_data = [[ 'Sarcasm', 'Image', 'Instagram', 'No Song', 'Bright Colors' ]]
prediction = model.predict(sample_data)
print("Predicted Popularity:", "Popular" if prediction[0]==1 else "Not Popular")
```

## 📌 How to Run
- 1. Clone the repository or download the project
- 2. Install dependencies
pip install pandas numpy seaborn matplotlib scikit-learn

- 3. Run the script
python meme_popularity_prediction.py

## 🎯 Results
- Predicts meme virality with over 85% accuracy

- Helps analyze which features make memes popular

- A fun application of machine learning in social media analytics
