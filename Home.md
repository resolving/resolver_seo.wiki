Resolver SEO is a gem that combines data from:

1. Models from the webapp
2. Data from Google Analytics
3. Data from scraping Google

The data is stored in Mongo using Mongoid. Data that varies over time - Case File Counts, Landing Page Counts are stored in monthly records. Scrapes of Google have a created_at timestamp so are a snapshot of the time they are created.

