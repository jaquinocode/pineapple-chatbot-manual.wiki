### 1. Run `main.py` to begin crawling

This will create multiple text files. One of which will have all the gathered data in a CSV format. This program is Multi-threaded, but it will still take a while for it to crawl the whole website.

### 2. Run `populate.py` to store the crawled data

You will need to enter the proper credentials for the MySQL database and the project directory in `populate.py`. Reminder, you will also need a table named `termXurlXkeywords`.  