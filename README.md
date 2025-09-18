mkdir skin-disease-prediction
cd skin-disease-prediction

# create minimal files
echo "# Skin Disease Prediction" > README.md
echo "venv/\n__pycache__/\n*.pyc\nmodels/\ndata/" > .gitignore
echo "numpy\npandas\ntensorflow\nscikit-learn\njupyter\nshap\nlime" > requirements.txt
mkdir src data notebooks
