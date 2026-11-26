# Delhi Property Market Analysis

Delhi NCR ke MagicBricks property listings ka analysis: cleaning, EDA, price prediction, sasti listings ki pehchaan, aur dashboard. Poora kaam `Delhi_Property_Analysis.ipynb` mein hai.

## Dataset
- `MagicBricks.csv`: 1,259 listings (asking prices, single snapshot, Delhi only)

## Files
- `Delhi_Property_Analysis.ipynb`: main notebook
- `Delhi_Property_Analysis_executed.ipynb`: outputs ke saath
- `MagicBricks.csv`: input data

## Key results
- Clean listings: 1,146
- Median price: ~₹140 lakh, median ₹/sq ft: ~₹11,374
- Sabse mehenge: Hauz Khas Enclave (~₹26,900/sq ft). Sabse sasta: Chhattarpur Enclave Phase 2 (~₹4,400/sq ft)
- New property ka ₹/sq ft resale se ~30% zyada hai
- Price model: R² 0.86, MAPE ~28%

## Run karne ke liye
```bash
pip install pandas numpy matplotlib scikit-learn ipywidgets jupyter
```
Notebook ke saath `MagicBricks.csv` rakho, phir **Restart & Run All** karo. Colab par notebook upload karke CSV upload karo.

## Limitations
- Asking prices hain, sale prices nahi
- Single snapshot, trend analysis possible nahi
- Kuch data errors hain, deal finder ki list manually verify karo
- Sirf Delhi ka data

## Disclaimer
Ye educational analysis hai, investment advice nahi.
