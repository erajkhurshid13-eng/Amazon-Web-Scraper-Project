# Amazon-Web-Scraper-Project
Amazon Web Scraping Using Python
A Python project that scrapes product data from Amazon
and tracks price changes over time.
What this project does
Builds a simple web scraper that extracts product title,
price, and rating from an Amazon product page and stores
the results in a CSV file. The scraper can be scheduled
to run automatically so you can track how a product's
price changes day by day.
Features
Scrapes product title, price, and rating
Appends results with timestamps to a CSV file
Can be automated to run on a schedule
Clean output ready for further analysis
Tools used
Python
BeautifulSoup
Requests
CSV
datetime
How to run
Clone the repository
Install dependencies: pip install beautifulsoup4 requests
Run the notebook: Amazon Web Scraper Project.ipynb
Check AmazonWebScraperDataset.csv for output
Note
Web scraping behaviour depends on the target website's
current structure. Amazon occasionally updates its page
layout which may require selector updates.
