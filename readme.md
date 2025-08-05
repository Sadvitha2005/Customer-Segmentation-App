### Features
- user data upload, raw data view, EDA
- Dynamic Segmentation based on user preferred no. of  groups and user preferred Features of Customers Data.
- Clustering Visualization.
- Dynamic prediction of the customers.
- Segmented group’s Data view and Download option.

![alt text](images/image.png)

---
### Architecture
- Frontend – Streamlit (For Data upload and segmentation)
- Format for Data upload – .csv, .xlsx Files
- Backend Processing – Python
- Libraries: streamlit, pandas, sklearn, matplotlib, seaborn, numpy 
- ML Algorithm –  KMeans Clustering 
---
#### 1. Create Virtual Environment
```bash
python -m venv myenv
```

#### 2. Activate Virtual Environment
```bash
source myenv/Scripts/activate
```

#### 3. Run command
```bash
streamlit run main.py
```

- Upload Datasets and perform Univariate and Multivariate Analysys and then Perform Clustering and Prediction

![alt text](images/cs5.png)
![alt text](images/cs6.png)