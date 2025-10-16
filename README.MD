# KMeans Clustering for Insurance Customer Segmentation

## 📋 Project Overview

This project demonstrates the application of **K-Means clustering** to segment medical insurance customers based on demographic and lifestyle attributes. The primary goal is to enhance premium pricing accuracy by validating existing customer risk classification frameworks using unsupervised learning.

### Business Client
**Sun Life Financial Centres (Kingston)**

### Objective
Apply K-Means clustering to segment customers and:
- Identify pricing inconsistencies across customer segments
- Propose adjustments to risk classification and premium structure
- Support batch evaluation of existing customers
- Enable real-time quoting for new prospects through web-based deployment

---

## 📊 Dataset Information

### Insurance Customer Segmentation Dataset

- **Source**: Healthcare analytics and insurance modeling dataset
- **Records**: 1,338 customer records
- **Features**: 7 columns (5 used for clustering)

#### Features Used for Clustering:
- `sex` - Binary (0 = Female, 1 = Male)
- `smoker` - Binary (0 = No, 1 = Yes)
- `age` - Numerical
- `bmi` - Numerical (Body Mass Index)
- `children` - Numerical (Number of children)

#### Additional Features:
- `region` - Categorical (not used in training)
- `charges` - Numerical (used for post-analysis validation)

---

## 🎯 Business Applications

This clustering solution enables:

1. **Risk Profiling**: Identify low-, medium-, and high-risk customer groups
2. **Pricing Optimization**: Evaluate average premiums across clusters to discover pricing mismatches
3. **Product Personalization**: Design cluster-specific insurance offerings
4. **Business Monitoring**: Link cluster assignments to actual claim trends
5. **Customer Onboarding**: Assign new customers to appropriate clusters for accurate quoting

---

## 🛠️ Technologies & Libraries

- **Python 3.x**
- **Machine Learning**: scikit-learn, K-Means clustering
- **Data Analysis**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **AWS**: SageMaker (for deployment)
- **Additional**: mxnet

---

## 📁 Project Structure

```
KMeans-Clustering-Insurance/
│
├── notebooks/
│   └── KMeans Clustering Insurance- ALL-Web.ipynb
│
├── presentation/
│   └── K-Means Clustering_ Sun Life Kingston.pptx
│
└── README.MD
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn scikit-learn mxnet
```

### Running the Analysis

1. Clone this repository
2. Navigate to the `notebooks/` directory
3. Open `KMeans Clustering Insurance- ALL-Web.ipynb` in Jupyter Notebook or VS Code
4. Run the cells sequentially to:
   - Load and explore the dataset
   - Perform data preprocessing and feature engineering
   - Apply K-Means clustering
   - Visualize customer segments
   - Analyze pricing patterns across clusters
   - Generate insights and recommendations

---

## 📈 Key Analysis Components

The notebook includes:

1. **Data Exploration**: Initial dataset analysis and statistical summaries
2. **Data Preprocessing**: Feature encoding and standardization
3. **Optimal Cluster Selection**: Elbow method and silhouette analysis
4. **K-Means Model Training**: Clustering implementation
5. **Cluster Profiling**: Detailed segment characteristics
6. **Pricing Analysis**: Premium evaluation across clusters
7. **Visualization**: Comprehensive charts and plots
8. **Business Recommendations**: Actionable insights for pricing strategy

---

## 📊 Expected Outcomes

- Identification of distinct customer segments with similar risk profiles
- Discovery of pricing inconsistencies between clusters
- Data-driven recommendations for premium adjustments
- Framework for ongoing customer segmentation and monitoring
- Deployment-ready model for real-time customer classification

---

## 📝 Notes

- This is a **Proof of Concept** demonstration
- The model uses unsupervised learning (no predefined labels)
- Results should be validated against actual claims data
- Regular model retraining is recommended as new data becomes available

---

## 👥 Use Case

This project is designed for insurance providers looking to:
- Optimize their pricing strategies using data-driven insights
- Segment their customer base for targeted product offerings
- Validate and improve existing risk classification systems
- Implement automated customer profiling for new prospects

---

## ✍️ Authors

- Aidan Hew  
- Alex Dobrovolskyy  
- Keaton Tom  
- Raymond Qiu

---

## 📄 License

This project is provided for educational and business demonstration purposes.

---

*Last Updated: October 2025*
