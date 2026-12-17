Mall Customer Segmentation & Targeted Marketing (K-Means Clustering)

An unsupervised machine learning and exploratory data analysis project segmenting 200 mall customers across demographic and behavioral attributes (Age, Gender, Annual Income, and Spending Score) using K-Means Clustering in Python to design targeted retail marketing strategies.

📌 Project Overview & Business Objective

Retailers often waste marketing spend by running one-size-fits-all promotions across diverse shopper bases. This project applies statistical EDA and K-Means clustering to:
• Uncover relationships between customer demographics, earning power, and spending habits
• Determine optimal customer groupings using the Elbow Method (Within-Cluster Sum of Squares / Inertia)
• Profile distinct customer personas and align each segment with actionable retention and upsell campaigns

🛠️ Tech Stack & Methodologies

• Language: Python 3.10
• Data Manipulation: Pandas, NumPy
• Machine Learning & Preprocessing: Scikit-Learn (KMeans, StandardScaler), One-Hot Encoding (pd.get_dummies)
• Data Visualization: Matplotlib, Seaborn (KDE plots, Box plots, Pair plots, Correlation Heatmaps, Cluster Scatter plots)

🔍 Exploratory Data Analysis (EDA) Highlights

• Dataset Integrity: 200 unique customer records with 0 missing values and 0 duplicates.
• Demographic Split: 56% Female (112) vs. 44% Male (88).
• Baseline Averages:
	• Age: 38.85 years (Female: 38.10 | Male: 39.81)
	• Annual Income: $60.56k (Female: $59.25k | Male: $62.23k)
	• Spending Score (1–100): 50.20 (Female: 51.53 | Male: 48.51)
• Correlation Insights:
	• Age vs. Spending Score (r = -0.33): Moderate negative correlation—younger shoppers tend to spend more actively than older cohorts.
	• Annual Income vs. Spending Score (r = 0.01): Near-zero linear correlation, proving that high income alone does not guarantee high mall spending and reinforcing the need for non-linear clustering.

🧩 K-Means Clustering & Customer Personas


1. Univariate Clustering (Annual Income, k = 3)

Using the Elbow Method, income naturally divides into three tiers:
• Low-Income Tier: Avg Income $36.35k | Avg Age 40.02 | Avg Score 50.08
• Middle-Income Tier: Avg Income $71.80k | Avg Age 38.07 | Avg Score 49.88
• High-Income Tier: Avg Income $108.18k | Avg Age 37.55 | Avg Score 52.00

2. Bivariate Clustering (Annual Income × Spending Score, k = 5)

Evaluating Inertia across k = 1..10 identified an optimal elbow at 5 distinct behavioral segments:

Cluster	Persona Name	Avg Age	Avg Income	Avg Spending Score	Gender Split (F / M)	Recommended Marketing Strategy
Cluster 0
	VIP / High-Value Champions	32.7	$86.5k	82.1	53.8% / 46.2%	Primary Target: Offer VIP loyalty tiers, early product launches, and personalized concierge perks to maximize retention.
Cluster 1
	Steady Mainstream Shoppers	42.7	$55.3k	49.5	59.3% / 40.7%	Volume Anchor: Drive repeat visits through seasonal bundles, points-based rewards, and mid-tier promotions.
Cluster 2
	Affluent Savers (Untapped Potential)	41.1	$88.2k	17.1	45.7% / 54.3%	High-Upside Conversion: High earning power but low spend—target with quality-focused messaging, exclusive brand showcases, and tailored incentives.
Cluster 3
	Budget-Conscious / Low Engagement	45.2	$26.3k	20.9	60.9% / 39.1%	Low-Cost Automation: Minimize paid acquisition spend; engage primarily via clearance alerts and essential value deals.
Cluster 4
	Young Impulse Spenders	25.3	$25.7k	79.4	59.1% / 40.9%	Trend & Flash Campaigns: High spend despite lower income—target with social media drops, student discounts, and flash sales.


3. Multivariate Preprocessing

• Encoded Gender into binary features (pd.get_dummies(drop_first=True)) and standardized Age, Annual Income, Spending Score, and Gender_Male using StandardScaler to ensure equal feature weighting for multi-dimensional distance calculations.
