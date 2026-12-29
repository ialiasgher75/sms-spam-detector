# SMS Spam Detection: English and Roman Urdu
NLP project (Natural Language Processing course) that classifies SMS as spam or ham.

## Method
Text cleaning (NLTK) -> TF-IDF -> Naive Bayes, Logistic Regression, SVM (scikit-learn).
Best model: SVM (accuracy 0.989, F1 0.967 on the combined test set; 0.909 on an independent Roman Urdu set).

## Datasets
- UCI SMS Spam Collection (Almeida & Hidalgo, 2011)
- Roman Urdu Phishing SMS Dataset (Siddiq, 2026), Zenodo, CC BY 4.0: https://doi.org/10.5281/zenodo.21810885
- roman_urdu_spam_dataset.csv: small self-built set (1 real message plus generated variations), used only as an independent test

## How to run
Open SMS_Spam_Detection.ipynb in Google Colab and choose Runtime -> Run all.
The notebook downloads the datasets from the data/ folder automatically.

## Group members
Ali Asgher (BSE-23S-156)  
Shariq Hussain (BSE-23S-132) 
