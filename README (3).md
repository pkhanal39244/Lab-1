# MSCS_634_Lab_1

# Brain Tumor Feature Analysis

### Course: MSCS 634 – Data Science and Machine Learning

### Lab Title: Data Visualization, Preprocessing, and Statistical Analysis

## Purpose of the Lab

The objective of this lab was to explore, visualize, preprocess, and analyze the “Brain Tumor.csv” dataset, which contains 5,762 samples and 15 columns of first- and second-order statistical features extracted from brain tumor images. The dataset includes image identifiers, quantitative texture and intensity features, and a binary target variable “Class”, where 1 indicates a tumor and 0 denotes a non-tumor.

This lab emphasized applying core data science techniques using Python libraries such as pandas, numpy, matplotlib, and seaborn. Key tasks included data visualization, cleaning, statistical analysis, and correlation assessment. Each step provided insights into the dataset’s structure, inter-feature relationships, and overall quality, laying the foundation for future predictive modeling or diagnostic interpretation.

# Key Insights from Visualizations and Statistical Analysis

Exploratory visualizations revealed several important observations:

Scatter plots of Mean vs. Variance highlighted distinct clusters between tumor and non-tumor images, suggesting that pixel intensity statistics are useful for classification.

Histograms and box plots showed skewed distributions and outliers in features like Contrast and Skewness.

Bar and pie charts confirmed moderate class imbalance, with slightly more non-tumor samples than tumor cases.

Preprocessing steps included:

Missing values: None detected, confirming data completeness.

Outlier removal: 1,089 outliers were identified using the Interquartile Range (IQR) method and removed, reducing the dataset from 3,762 to 2,673 entries.

Feature selection and sampling: The non-numeric “Image” column was removed, and a 50% random sample was created for easier handling.

Scaling: Applied Min-Max normalization and Z-score standardization to bring all numerical features to comparable scales.

Statistical analysis provided additional insights:

Descriptive statistics: Mean intensity (Mean = 9.48) and Variance (≈711) showed moderate central tendency but wide variability, indicating heterogeneous image textures.

Correlation analysis: Strong correlations were observed between Mean & Variance (r = 0.78), Energy & ASM (r = 0.96), and Entropy & Homogeneity (r = 0.99). Class exhibited moderate positive correlation with Variance and Dissimilarity and negative correlation with Energy and Homogeneity, suggesting uniform texture may inversely relate to tumor presence.

# Challenges and Key Decisions

Several challenges arose during the lab:

Extreme outliers: Skewed visualizations and statistical measures required systematic removal via the IQR method while preserving data integrity.

Near-constant features: Attributes such as “Coarseness” showed minimal variation, necessitating careful interpretation to avoid misleading conclusions.

Scaling considerations: Both Min-Max and Z-score normalization were applied to ensure feature comparability without distorting data distributions.

Computational efficiency vs. interpretability: A 50% random sampling was performed to reduce processing time while maintaining representative patterns for analysis.

Overall, the lab reinforced the importance of careful preprocessing, feature assessment, and visualization in understanding complex biomedical datasets. These steps ensure high-quality data inputs for subsequent predictive modeling and robust diagnostic analysis.
