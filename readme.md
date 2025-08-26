# Consumer Shopping Behavior Analysis

**Market Research Study Using Customer Segmentation and Statistical Analysis**

This project analyzes consumer purchasing patterns to identify distinct customer segments and provide actionable marketing insights using data science techniques.

## Project Overview

Using a dataset of 3,900 consumer shopping records, this analysis employs K-means clustering and statistical testing to segment customers and derive targeted business strategies.

**Key Findings:**
- Identified 3 statistically distinct customer segments
- Subscription status and gender are primary differentiating factors
- 73% of customers represent subscription conversion opportunities
- Each segment requires different marketing approaches

## Business Impact

**Segment 1: Casual Male Shoppers (41%)**
- Quarterly purchase frequency, no subscriptions
- Strategy: Subscription conversion campaigns with value-driven messaging

**Segment 2: Active Female Shoppers (32%)**  
- Bi-weekly purchase frequency, no subscriptions
- Strategy: Loyalty program development and premium upselling

**Segment 3: Committed Subscribers (27%)**
- Annual purchase frequency, 100% subscription rate
- Strategy: Retention programs and referral incentives

## Methodology

- **Sample Size**: 3,900 consumer records
- **Clustering Method**: K-means with standardized features
- **Validation**: Silhouette analysis (optimal K=3, score=0.196)
- **Statistical Testing**: ANOVA and Chi-square tests for segment validation
- **Key Variables**: Age, purchase amount, review ratings, purchase frequency, subscription status

## Technical Implementation

**Tools Used:**
- Python (pandas, scikit-learn, matplotlib, seaborn)
- Jupyter Notebook for analysis workflow
- Statistical testing with scipy

**Files:**
- `consumer_behavior_analysis.ipynb` - Complete analysis workflow
- `data/shopping_trends_updated.csv` - Consumer shopping dataset
- `requirements.txt` - Python dependencies

## Statistical Validation

Segments show significant differences in:
- Gender distribution (χ²=3900.00, p<0.001)
- Subscription status (χ²=3900.00, p<0.001) 
- Previous purchase history (F=3.11, p<0.05)

## Installation & Usage

```bash
pip install -r requirements.txt
jupyter notebook consumer_behavior_analysis.ipynb
