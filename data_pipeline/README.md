#############################################################

1.The data_pipeline module shows how to scrape a website from scratch and save it into dataframe with 60 entries.

2.I have scraped 60 entries of book details from page 1,2,3 of bookstoscrape website using "requests" and "beautifulsoup" libraries.

3.We need to install "beautifulsoup" and "requests" using pip that is mentioned in "requirements.txt" file

4.scraped details are put into a pandas data frame and cleaned the data.

5.Converted the price_gbp column and created "price_inr" column with with conversion rate "1 GBP=105.50 INR".

6.converted the text rating into numbers.
7.converted availability column into boolean.

8.Designed SQlite schema of name "Books_Info.db". which is uploaded here.

9.Created tables - "books" and "categories".with category_id as primary key and foreign key.

10.with sqlite3 queried the schema and printed the output.
5 sql queries and 2 join queries and also printed two queries in using pandas merge and boolean masking outputs and compared with sql outputs. 

#############################################################