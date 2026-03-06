# **Web Scraping and Analysis of Flipkart Laptop Data for Informed Purchase Decisions**
## Project Overview
The rapid growth of e-commerce platforms has created a massive amount of product data available online. However, this information is often unstructured, inconsistent, and difficult to analyze directly, making it challenging for users to compare products and make informed purchase decisions.

This project demonstrates how web scraping, data preprocessing, and exploratory data analysis (EDA) can be applied to transform raw product listings from Flipkart into a structured analytical dataset.

By analyzing laptop specifications, pricing trends, and customer engagement metrics, the project identifies key patterns in the laptop market and highlights the configurations that provide the best value for users.
PPT

## Problem Statement

Online e-commerce platforms provide large amounts of laptop information with different specifications, prices, and ratings. However, this data is often scattered, unstructured, and difficult to compare directly.

Key challenges include:
- Difficulty comparing laptop specifications across brands.
- Lack of structured datasets for analysis.
- Users struggle to identify laptops that provide best value for money.
- Need for an analytical approach to support smart purchase decisions. 

## Project Objectives
- Collect laptop product information from Flipkart using web scraping techniques.
- Transform unstructured HTML data into a structured dataset.
- Perform data preprocessing and cleaning to improve data quality.
- Analyze trends in price, ratings, RAM, storage, and processor configurations.
- Identify patterns that support data-driven laptop purchase decisions. 

## Example Analysis Questions
- Which laptop brands are most available on Flipkart?
- How does laptop price vary across brands and specifications?
- What is the relationship between price and ratings?
- Which configurations provide the best value for money?
- What RAM and storage combinations are most preferred?

# Data Source
- **Platform**: Flipkart
- **Category**: Laptop Products
- **Website**: https://www.flipkart.com/search?q=laptops&otracker=search&otracker1=search&marketplace=FLIPKART&as-show=on&as=off
- **Extraction Method**: Python Web Scraping
- **Data Format**: Raw HTML → Structured Dataset

## Key Columns
- **Brand** – Laptop manufacturer
- **Processor** – CPU type
- **RAM (GB)** – Memory capacity
- **Storage (GB)** – Internal storage
- **Ratings** – Average customer rating
- **Review Counts** – Number of customer reviews
- **Discount** – Discount percentage
- **Price** – Final selling price

# Project Workflow
## Web Scraping/Data Collection

Laptop data was collected using Python-based web scraping techniques.

Key steps included:

- Sending HTTP requests to the Flipkart search page
- Parsing HTML content using scraping libraries
- Extracting product attributes such as price, ratings, and specifications
- Converting the extracted data into a structured tabular dataset

## Data Preprocessing

The raw scraped dataset contained messy and unstructured values. Data preprocessing steps included:
- Handling missing values
- Removing unwanted symbols and text
- Converting data types
- Creating structured columns
- Validating dataset integrity

After preprocessing, the dataset was transformed into a clean and structured dataset suitable for analysis. 

# Exploratory Data Analysis

The analysis was performed using Univariate, Bivariate, and Multivariate techniques.
## Univariate Analysis

Univariate analysis was used to examine the distribution of individual variables such as price, ratings, RAM, storage, and review counts.

### Observations :
- Most laptops are priced between ₹40,000 and ₹80,000, indicating a strong mid-range market.
- Customer ratings are mostly between 4.0 and 4.5, showing high user satisfaction.
- 16GB RAM and 8GB RAM are the most common memory configurations.
- 512GB storage is the most frequently available storage option.

## Bivariate Analysis

Bivariate analysis explored relationships between laptop specifications and price.
### Observations :
- Laptop price increases with higher RAM capacity.
- A strong relationship exists between original price and final selling price.
- Premium processors are generally associated with higher-priced laptops.
- 1-year warranty is the most common across brands.

## Multivariate Analysis

Multivariate analysis examined combined effects of brand, processor, RAM, and storage.
### Observations :
- The most common configuration is 16GB RAM + Intel processor + 512GB storage.
- Lenovo, ASUS, and HP dominate the laptop listings.
- 8GB and 16GB RAM laptops represent the majority of available devices.

## Key Insights
- Mid-range laptops dominate the market, with most priced between ₹40,000 and ₹80,000.
- 16GB RAM and 512GB storage are the most common configurations.
- Intel processors dominate across brands, while Apple laptops occupy the premium segment.
- Price strongly correlates with RAM and original price, indicating hardware configuration drives cost.
- Brands like Lenovo, ASUS, and HP have the highest number of listings, showing strong market presence. 

## Tools & Technologies Used
- Python
- BeautifulSoup/Requests(Web Scraping)
- Regular Expressions (Regex)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Conclusion

This project demonstrates how web scraping and data analysis can transform unstructured e-commerce data into meaningful insights.

The analysis helps understand:
- Laptop market trends
- Popular configurations
- Price drivers
- Customer preferences

The same approach can be extended to analyze other product categories and support data-driven decision making in e-commerce analytics.
