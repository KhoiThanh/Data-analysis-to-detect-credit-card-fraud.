# Phân tích Gian lận Thẻ Tín dụng | Credit Card Fraud Analysis

## Dataset : "https://www.kaggle.com/datasets/sunnykenneth/credit-fraud-detection"

[🇻🇳 Tiếng Việt](#tiếng-việt) | [🇬🇧 English](#english)

---

## 🇻🇳 Tiếng Việt

### Giới thiệu
Dự án tập trung vào phân tích và phát hiện gian lận thẻ tín dụng bằng các phương pháp thống kê và học máy.

## Nội dung Dự án

### Phân tích Dữ liệu
- Phân tích thống kê dữ liệu thẻ tín dụng và giao dịch
- Kiểm định giả thuyết (ANOVA, Chi-square)
- Tính toán hệ số phương sai (VIF)
- Phân tích phương sai trong các biến độc lập

### Xây dựng Mô hình
- **Hồi quy Logistic** (Logistic Regression)
- **Cây Quyết định** (Decision Tree Classification)
- Đánh giá hiệu suất: Confusion Matrix, ROC-AUC, Classification Report

### Trực quan hóa
- Matplotlib, Seaborn: Biểu đồ phân tích
- Tableau: Dashboard tương tác (Book1.twb)

## Cấu trúc Dự án
```
.
├── Phân_tích_gian_lận_thẻ_tín_dụng.ipynb   # Notebook chính
├── Book1.twb                                # Dashboard Tableau
├── Data/                                    # Dữ liệu
│   └── TableauTemp/
├── Image/                                   # Hình ảnh kết quả
└── README.md                                # Tệp này
```

## Công cụ & Thư viện

### Phân tích Dữ liệu
- **pandas**: Xử lý dữ liệu
- **numpy**: Tính toán số học
- **scipy**: Kiểm định thống kê

### Học Máy
- **scikit-learn**: Xây dựng và đánh giá mô hình
- **statsmodels**: Phân tích thống kê nâng cao

### Trực quan
- **matplotlib**: Biểu đồ cơ bản
- **seaborn**: Trực quan hóa nâng cao
- **Tableau**: Dashboard tương tác

## Hướng dẫn Sử dụng

### Cài đặt Thư viện
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels
```

### Chạy Notebook
1. Mở file `Phân_tích_gian_lận_thẻ_tín_dụng.ipynb`
2. Cập nhật đường dẫn dữ liệu trong ô lệnh cấu hình
3. Chạy tất cả các ô lệnh (Run All)

### Xem Dashboard
Mở file `Book1.twb` bằng **Tableau Desktop** hoặc **Tableau Reader**

## Dữ Liệu
- **cc_info.csv**: Thông tin thẻ tín dụng
- **transactions.csv**: Giao dịch và nhãn gian lận

## Tác giả
**Nguyễn Thanh Khởi**

## Ghi chú
- Phần trực quan hóa sử dụng bộ màu tự định nghĩa

---

## 🇬🇧 English

### Introduction
This project focuses on analyzing and detecting credit card fraud using statistical methods and machine learning techniques.

### Project Contents

#### Data Analysis
- Statistical analysis of credit card and transaction data
- Hypothesis testing (ANOVA, Chi-square)
- Variance Inflation Factor (VIF) calculation
- Variance analysis of independent variables

#### Model Building
- **Logistic Regression**
- **Decision Tree Classification**
- Performance evaluation: Confusion Matrix, ROC-AUC, Classification Report

#### Visualization
- Matplotlib, Seaborn: Analysis charts
- Tableau: Interactive dashboard (Book1.twb)

### Project Structure
```
.
├── Phân_tích_gian_lận_thẻ_tín_dụng.ipynb   # Main notebook
├── Book1.twb                                # Tableau dashboard
├── Data/                                    # Data folder
│   └── TableauTemp/
├── Image/                                   # Result images
└── README.md                                # This file
```

### Tools & Libraries

#### Data Analysis
- **pandas**: Data manipulation
- **numpy**: Numerical computing
- **scipy**: Statistical tests

#### Machine Learning
- **scikit-learn**: Model building and evaluation
- **statsmodels**: Advanced statistical analysis

#### Visualization
- **matplotlib**: Basic charts
- **seaborn**: Advanced visualization
- **Tableau**: Interactive dashboards

### Usage Guide

#### Install Libraries
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels
```

#### Run Notebook
1. Open file `Phân_tích_gian_lận_thẻ_tín_dụng.ipynb`
2. Update data paths in the configuration cell
3. Run all cells (Run All)

#### View Dashboard
Open file `Book1.twb` with **Tableau Desktop** or **Tableau Reader**

### Data
- **cc_info.csv**: Credit card information
- **transactions.csv**: Transactions and fraud labels

### Author
**Nguyen Thanh Khoi**

### Notes
- Visualization uses a custom color palette

