# Project Proposal - Snehitha Mamidi and Carlo Capuz - 4/14/2020

1. Motivation - Snehitha Mamidi

The project we decided is based on my personal experience. When I came to the U.S. for the first time, it became difficult for me to have a place to stay. So, the only option I have is Airbnb. I just booked the Airbnb but it is not that good and it doesn't value for my money. I think that this project will be very useful for people who come to a new place or need a place to stay. It provides all the information about the Airbnb information like room type which they prefer, highest reviewed Airbnb. Price matters a lot and the location which they prefer to stay. This project gives information based on the user's preference.

2. Objectives - Carlo Capuz
* Organizes data into a more structured format for readability
* Sorts data according to desired output
* Compiles data into user’s preference
* Constructs organized output

3. Approach/Methodology - Carlo Capuz

The project processes New York City’s Airbnb listings. We acquired the dataset through a website called Kaggle. The dataset consists of metrics and information regarding Airbnb listings in New York City. It contains information to find out about a specific Airbnb listing, geographical availability, required metrics to form predictions and draw conclusions. The dataset is collected from a website called Inside Airbnb - an independent, non-commercial open source data tool.

Generally the project will be working with strings, lists and dictionaries. To process the data, It will utilize an accumulator pattern and iteration with strings, lists and dictionaries. We will be applying concatenation for string formatting. We will also be working with files. We are going to be reading data from a CSV file and will be writing to a CSV file. We will also use aggregate functions to be able to simplify a huge amount of data.

**source**: https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data#AB_NYC_2019.csv

4. Expected Results - Snehitha Mamidi

In order to process the data of airbnb listings, we will be using spreadsheet functions to process data. By using spreadsheet functions we can filter and sort the data to find the results. We can make calculations in the spreadsheet by using some formulas. For this airbnb data we can sort the data like room type, for this we can use IF function in spreadsheet to get how many numbers of same room types are there in the city. We can also sort the price of the airbnb from smallest to largest in the spreadsheet. There is another option like we can find the average price of all the airbnb's in a particular neighborhood, for this we can use the average function to find out the results. We will be having an aggregate function in a spreadsheet where we can find average,sum,mode,max,min,sorting from largest to smallest or either way. By using these spreadsheet functions we can view the results.

The results will be constructed in an organized manner depending on the user's preference. We will be providing methods that will organize the data of airbnb listings in some manner like sorting it by neighborhood, reviews, price, the type of room they prefer, minimum number of nights they want to stay. The results are presented in a csv format, like spreadsheet or tabular format. The results that are finally produced is the organized data.

5. New Python Packages - Carlo Capuz

To be able to represent data effectively, we are thinking of using the Altair package. This package will help us visualize data through graphs and charts. We also want to use the Pandas library. This library will help us present our data in an organized manner. Instead of having the output on a terminal, we are planning on using Pandas to represent our data properly, like having our data in a dataframe. In addition to having a proper table, we are also planning on using Altair for data visualization. We wanted to have a chart or a graph to help the users see the data.

_**references:**_
* https://altair-viz.github.io/getting_started/overview.html
* https://pandas.pydata.org/pandas-docs/stable/getting_started/index.html#getting-started
* https://stackabuse.com/beginners-tutorial-on-the-pandas-python-library/

