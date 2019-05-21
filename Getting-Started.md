## What you need beforehand

* MySQL Database
  * Table named termXurlXkeywords
* Python3 installed
* Python Modules:
  * BeatifulSoup (bs4)
  * mysql.connector
  * spaCy
  * NLTK
  * Boto (AWS client for python)

## Helpful stuff to know
* We are using spaCy for New Entity Recognition (NER), the trained model, `new-model`, path should be updated in the DataExtractor class in `dataExtractor.py`.