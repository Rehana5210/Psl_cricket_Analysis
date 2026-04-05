# PSL Cricket Analysis - Tips for Data Analysis Report

This repository contains a comprehensive analysis of HBL PSL 2026 cricket player auction data, including tips and best practices for data analysis reports.

## 🐱 NEW: Kaggle Compatible! 

The `01_data_analysis.ipynb` notebook is now fully compatible with Kaggle! You can run this analysis in the cloud without uploading dataset files locally.

**See [KAGGLE_UPLOAD_GUIDE.md](KAGGLE_UPLOAD_GUIDE.md) for step-by-step instructions.**

## 1. installation by create a python virtual environment
It is recommended to create a python environment for your data analysis project. This can help you manage your dependencies and avoid conflicts between different projects. follow these steps:

````bash
# create a new virtual environment
python -m venv.venv
# conda deactivate
# activate the virtual environment in widows using git bash
source .venv/Scripts/activate
````
## 2. install the required packages
After activating the virtual environment, you can install the required packages using pip. It is recommended to create a requirements.txt file that lists all the packages and their versions that are required for your project. You can then install the packages using the following command:

# create a requirements.txt file and add libraries inside it
# install the required packages 
pip install -r requirements.txt

````bash
pip install ipykernel openpyxl
````
## 3. create a jupyter notebook
Jupyter notebooks are a great way to document your data analysis process. They allow you to combine code, text, and visualizations in a single document. You can create a new jupyter notebook using the following command:

````bash
jupyter notebook
````
# create a ipynb file
mkdir script
cd script
touch data_analysis.ipynb




