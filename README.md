# GMM-Launcher
Machine Learning-Based Ground Motion Model Launcher
Version: v1.1.2026
Official website: https://www.gmmlauncher.com

ABOUT
GMM Launcher is a standalone, coding-free Windows desktop application
for deploying pre-trained machine learning-based ground motion models
(ML-GMMs) and predicting peak ground acceleration (PGA). No Python
installation, programming experience or separate installation of
Python libraries is required to use the standalone application.

DOWNLOAD AND INSTALLATION
1. Visit https://www.gmmlauncher.com.
2. Register for a free account using an institutional or corporate
   email address, then log in.
3. Download the GMM Launcher Windows installer (.exe).
4. Run the downloaded installer and follow the installation wizard.
5. Launch GMM Launcher after installation.

The software is provided free of charge for non-commercial scientific
use. Registration is required only to download the installer.

QUICK START
Currently supported models: ANN (.h5), XGBoost (.json), Random Forest (.pkl)
and Support Vector Machine (.pkl).

1. Select the machine learning model type and load the trained model.
2. Load its original scaler (.pkl), if available (strongly recommended).
3. Import an input dataset (.csv or .xlsx).
4. Map the dataset columns to the model's trained input features.
5. Specify the output PGA column name and save the feature mapping.
6. Click Run Prediction and enter an output filename.

The resulting CSV or Excel file is saved in the input dataset's
directory, preserving its original columns and adding the predicted
PGA column. The original dataset is not modified.

Use the original scaler whenever possible and verify the input feature
definitions and units against those used during model training.
Scaler-free prediction is a fallback and may reduce reliability.

RESOURCES AND DOCUMENTATION
This GitHub repository and the official website provide:
- Python source files (GUI.py and PredictorEngine.py).
- User guide with detailed instructions and troubleshooting.
- License information.
- Reproducible example materials, including trained models,
  associated scalers, input dataset and prediction output.

The website also provides software releases, installation information
and access to the free Windows installer. Source code, documentation
and example materials are publicly accessible without login or payment.

LICENSE
Creative Commons Attribution-NonCommercial-NoDerivatives 4.0
International (CC BY-NC-ND 4.0).
https://creativecommons.org/licenses/by-nc-nd/4.0/
