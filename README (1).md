# County Rainfall and Planting Advisory

- **Project Summary:** This project analyses monthly rainfall data from five counties using Python and NumPy to identify rainfall patterns and recommended planting windows.
- **How to Run:** Open rainfall_analysis.ipynb in Google Colab, install dependencies using pip install -r requirements.txt, and run all cells from top to bottom.
- **Planting Advisory:** Nairobi, Nakuru, Kisumu and Mombasa have April-May as their recommended planting window, while Machakos has November-December.

## Files
- rainfall_analysis.ipynb - Main analysis notebook.
- rainfall_summary.csv - County rainfall summary.
- requirements.txt - Required Python package.

## Data Quality
Invalid Machakos readings for April and September were replaced with the rounded average of valid readings (68 mm). Planting recommendations are based on the supplied rainfall data and should be considered alongside local conditions and weather forecasts.
