# What Makes Hurley's Saloon So Popular and Why Do People Keep Coming Back?

### Project Description

I started this project with two questions about my mom's restaurant, Hurley's Saloon: How are people finding us, and what makes them want to come back? Using the Google Analytics Data API, I collected information about website traffic, visitor locations, popular pages, and new versus returning website visitors. But Google Analytics can only tell me so much about our customers, considering someone visiting our website doesn't necessarily mean they're walking through the restaurant's doors. So I also collected Google reviews to get a better idea of what people actually thought about Hurley's and what might make them want to return.

### Rationale

Hurley's has been around for a long time, and since I've recently started helping out with marketing and events, I've been wondering what exactly has kept it so popular all these years. Is it the location, the history, the staff, the food, or some combination of everything? We're also trying to attract more NYC locals and younger customers without losing what our longtime regulars already love about the place. I figured this project would be a good opportunity to use what I've learned in Python to investigate something that could actually help the business.

### Workflow

I started by creating a project in Google Cloud and connecting to Hurley's Google Analytics account using the Google Analytics Data API, which turned out to be a little more complicated than I expected. Once I got that working, I used Python in JupyterLab with google-analytics-data and google-auth-oauthlib to request different types of website data, then used Pandas to organize everything into DataFrames and save them as CSV files. For the Google reviews, I used Google Takeout to download the available review data and organized the ratings, dates, and review text using Pandas. From there, I looked for recurring themes like staff, atmosphere, food, and location and created visualizations to help compare the results.

### Further Uses

One of the nice things about this project is that it doesn't have to end once I turn it in. Now that I have the code set up, Im planning on collecting more Google Analytics data and comparing how the website traffic changes over time. I could also expand the review analysis to see whether the things people appreciate about Hurley's change over the years or bring in data from Toast to compare online activity with actual restaurant sales. Eventually, I'd like to turn everything into some sort of functional tool where we can look at the data and hopefully make some better marketing decisions instead of just guessing what's working.

### Files

- **hurleys_data_collection.ipynb** -Jupyter notebook containing the code I used to connect to Google Analytics, request data, and organize the results
- **hurleys_locations.csv** - Website visitor locations and traffic sources
- **hurleys_pages.csv** - Website pages and their page view counts
- **hurleys_returning.csv** - New and returning website visitor data
- **hurleys_daily_traffic.csv** - Daily website session counts
- **hurleys_events.csv** - Website events and how often they occurred
- **hurleys_review_analysis.ipynb** - Jupyter notebook that reads the customer reviews from my Google Business Profile Takeout export
- **hurleys_google_reviews.csv** - Google review data, including ratings, dates, the month each review was last updated, and review text... using this to look for patterns in customer experiences
- **reviews_by_rating.csv** - Number of reviews for each star rating
- **reviews_by_month.csv** - Number of reviews by the month they were last updated in New York

### Google Analytics Exports

The six Google Analytics CSVs in `data/analytics/` cover the available reporting history from August 25, 2021 through December 3, 2026. For comparisons with Google reviews, use the `Date` column in `hurleys_daily_traffic.csv`. It uses the Analytics property's New York time zone and has a row for every day in 2025. Google Analytics returned no daily row for May 28, 2024.

`hurleys_locations.csv` and `hurleys_analytics.csv` contain the same refreshed locations and traffic sources report. The second file keeps the row index used by my earlier export.

### Running the Review Notebook

With JupyterLab and Pandas 2.0 or newer installed, open JupyterLab from the project folder. Keep the `Google Business Profile` folder next to `hurleys_review_analysis.ipynb`, then open the notebook and choose **Run → Run All Cells**. The CSVs are saved in `data/csv/`. The review dates use New York time on a 12-hour clock. Reviews with just a star rating still count, and their review text is left blank.

The Takeout folder and generated CSVs are ignored by Git. Clear the notebook outputs before committing it so the review preview stays local.
