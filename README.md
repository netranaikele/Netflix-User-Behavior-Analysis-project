# 🎬 Netflix User Behavior Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-1.5+-green.svg)](https://pandas.pydata.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-orange.svg)](https://scikit-learn.org)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5+-red.svg)](https://matplotlib.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> A comprehensive data analysis project that explores Netflix user viewing patterns, preferences, and behavior using machine learning techniques for user segmentation and content recommendations.

## 📊 Project Overview

This project analyzes Netflix user behavior data to extract meaningful insights about viewing patterns, user preferences, and engagement metrics. The analysis includes:

- **User Segmentation** using K-Means clustering
- **Content Recommendation System** using TF-IDF and cosine similarity
- **Viewing Pattern Analysis** across different time periods
- **Statistical Testing** for weekend vs weekday viewing habits
- **Churn Risk Assessment** based on recent activity

## 🚀 Features

### 📈 Data Analysis & Visualization
- Genre popularity analysis
- Device usage patterns
- Country-wise viewing preferences
- Temporal viewing trends
- Watch duration distributions

### 🤖 Machine Learning
- **User Clustering**: K-Means segmentation based on viewing behavior
- **Recommendation Engine**: Content-based filtering using TF-IDF
- **Statistical Analysis**: Hypothesis testing for viewing patterns

### 🎯 Business Intelligence
- User churn risk identification
- Binge-watching pattern detection
- Content performance metrics
- Geographic viewing insights

## 📁 Project Structure

```
Netflix-User-Behavior-Analysis/
├── Netflix_User_Behavior_Analysis.ipynb    # Main analysis notebook
├── netflix_user_data.csv                   # Dataset
├── README.md                               # This file
├── .gitignore                              # Git ignore rules
├── .gitattributes                          # Git LFS configuration
└── .ipynb_checkpoints/                     # Jupyter checkpoints
```

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Dependencies
```bash
pip install pandas numpy matplotlib scikit-learn scipy ipywidgets pathlib
```

### Quick Start
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Netflix-User-Behavior-Analysis-project.git
   cd Netflix-User-Behavior-Analysis-project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook Netflix_User_Behavior_Analysis.ipynb
   ```

4. **Ensure data file placement**
   - Place `netflix_user_data.csv` in the project root directory
   - Alternative: place in `/mnt/data/` directory

## 📊 Dataset Structure

The dataset contains the following columns:

| Column | Type | Description |
|--------|------|-------------|
| `User_ID` | object | Unique user identifier |
| `Show_Title` | object | Name of the watched show |
| `Genre` | object | Show genre category |
| `Watch_Date` | object | Date when content was watched |
| `Watch_Duration` | int64 | Duration watched in minutes |
| `Device` | object | Device used for viewing |
| `Country` | object | User's country |

## 💡 Usage

### Running the Analysis
1. Open the Jupyter notebook: `Netflix_User_Behavior_Analysis.ipynb`
2. Run all cells sequentially to reproduce the analysis
3. The notebook will automatically detect and load the dataset
4. All visualizations and results will be generated inline

### Key Functions Available
- **Data Preprocessing**: Automatic date parsing and feature engineering
- **Visualization Functions**: Pre-built plotting functions for different analysis aspects
- **User Segmentation**: K-Means clustering implementation
- **Recommendation Engine**: Content-based similarity matching
- **Statistical Testing**: Bootstrap and t-test implementations
- **Risk Assessment**: Churn prediction based on activity patterns

## 📈 Key Insights

### User Segments Identified:
1. **Cluster 0**: High-duration viewers (120 min avg) with moderate activity
2. **Cluster 1**: Moderate viewers (98 min avg) with high engagement  
3. **Cluster 2**: Short-session viewers (70 min avg) with low activity

### Behavioral Patterns:
- No significant difference in weekend vs weekday viewing duration (p=0.365)
- 82.96% of users classified as at-risk based on 30-day inactivity
- Content-based recommendations show strong similarity matching

## 🎨 Visualizations

The project includes comprehensive visualizations:
- Genre popularity bar charts
- Device usage pie charts
- Country-wise viewing patterns
- Time series analysis of daily viewing
- User clustering scatter plots
- Watch duration histograms

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📋 Requirements.txt

```text
pandas>=1.5.0
numpy>=1.21.0
matplotlib>=3.5.0
scikit-learn>=1.0.0
scipy>=1.7.0
ipywidgets>=7.6.0
pathlib>=1.0.0
```

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

 

## 🙏 Acknowledgments

- Netflix for inspiring the analysis framework
- Scikit-learn community for machine learning tools
- Pandas development team for data manipulation capabilities
- Matplotlib for visualization tools

## 📞 Support

If you encounter any issues or have questions:
1. Check the [Issues](https://github.com/yourusername/Netflix-User-Behavior-Analysis-project/issues) page
2. Create a new issue with detailed description
3. Contact the maintainer directly

---

⭐ **Star this repository if you found it helpful!** ⭐
