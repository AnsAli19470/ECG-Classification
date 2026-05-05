# ECG Classification using Deep Learning

## 📌 Overview

This project focuses on the classification of ECG (Electrocardiogram) signals using deep learning techniques. The goal is to accurately identify different types of heartbeats from ECG data using models like CNN, LSTM, and a hybrid architecture.

---

## 📂 Dataset

The dataset used in this project is based on the MIT-BIH Arrhythmia dataset. It contains labeled ECG signals categorized into multiple heartbeat classes.

---

## ⚙️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib & Seaborn
* Scikit-learn
* TensorFlow / Keras

---

## 🔍 Project Workflow

### 1. Data Loading

* ECG dataset is loaded from CSV files
* Features and labels are separated for training and testing

### 2. Data Preprocessing

* Feature scaling using StandardScaler
* Reshaping data for deep learning models
* Class distribution analysis

### 3. Data Visualization

* Visualization of class imbalance using count plots

### 4. Model Building

Three models are implemented:

#### 📊 CNN Model

* 1D Convolutional layers
* Captures spatial patterns in ECG signals

#### 🔁 LSTM Model

* Bidirectional LSTM layers
* Captures temporal dependencies in signals

#### 🔀 Hybrid Model

* Combination of CNN + LSTM
* Leverages both spatial and temporal features

---

## 📈 Model Training

* Data split into training and testing sets (80/20)
* Models trained on labeled ECG signals
* Performance evaluated using accuracy and loss metrics

---

## 📊 Results

* Models are compared based on classification accuracy
* Hybrid model typically performs better due to combined feature extraction

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Install required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
   ```

3. Run the notebook:

   ```bash
   jupyter notebook ecg-classifications.ipynb
   ```

---

## 📌 Future Improvements

* Improve class balancing techniques
* Hyperparameter tuning
* Deploy model in real-time healthcare systems

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repo and submit a pull request.

---

## 📜 License

This project is for educational and research purposes.
