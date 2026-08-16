# Identify Customer Segments

An unsupervised-learning analysis of customer demographics for a German mail-order company. This project was completed as part of Udacity's **Identify Customer Segments** project, using data provided by Bertelsmann AZ Direct and Arvato Financial Solutions.

The analysis identifies demographic population segments and compares their representation among customers to help inform a marketing campaign.

## Project highlights

- Assessed and treated missing/unknown values.
- Removed high-missingness features and rows.
- Re-encoded categorical features and engineered features from mixed-type variables.
- Imputed remaining missing values and standardized the data.
- Applied Principal Component Analysis (PCA), retaining 10 components.
- Used K-Means clustering to segment the population into 10 groups.
- Compared population and customer cluster distributions to identify over- and under-represented customer segments.

## Results

The customer base is distributed differently from the general population. In particular, cluster 3 is over-represented among customers and appears associated with lower wealth and less favorable living conditions; several wealthier segments are under-represented.

For the full analysis, open [the notebook](Identify_Customer_Segments.ipynb) or the exported [HTML report](Identify_Customer_Segments.html).

## Repository contents

| File | Description |
| --- | --- |
| `Identify_Customer_Segments.ipynb` | Complete exploratory analysis, preprocessing, PCA, clustering, and interpretation. |
| `Identify_Customer_Segments.html` | Exported notebook report viewable in a browser. |
| `Data_Dictionary.md` | Description of the demographic features. |
| `requirements.txt` | Python dependencies. |
| `LICENSE` | MIT license for this repository's original code and documentation. |

## Run locally

1. Create and activate a virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place the course-provided CSV files in the repository root:

   - `Udacity_AZDIAS_Subset.csv`
   - `Udacity_CUSTOMERS_Subset.csv`
   - `AZDIAS_Feature_Summary.csv`

4. Launch Jupyter:

   ```bash
   jupyter notebook Identify_Customer_Segments.ipynb
   ```

## Data notice

The course-provided CSV files are proprietary material supplied for this Udacity project. They are deliberately excluded from this repository and must not be uploaded, redistributed, or committed. To run the notebook, obtain them through the official course materials and comply with the applicable data-use agreement. The MIT license applies only to this repository's original code and documentation; it does not grant rights to the course data.

## Technologies

Python, Jupyter Notebook, NumPy, pandas, scikit-learn, Matplotlib, and Seaborn.
