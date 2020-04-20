2. Implementation Design
        def total_listings_in_neighborhood_group(filename) - Carlo Capuz
            * Counts the total Airbnb listing in a neighborhood
            * This method will utilize the accumulation pattern to construct its output.
                I. What's the input? 
                    * Where does it come from?
                        A. The input is a filename that contains the whole data. It comes from an argument passed in by 
                            the caller of this method.
                    * How is the data organized and represented?
                        A. The data will be organized by counting the total listing on each neighborhood group and it will 
                           be represented as a dictionary, with neighborhood group as the key (string) and the total count 
                           as the value (integer). The input is a csv file, which is strings separated by commas.

               II. What’s the output?
                    * If a return value:
                        A. The data type of the return value is a dictionary - keys are string - neighborhood group and 
                           values are integers - total count.
                        B. There are no other methods that will take this output as their input.
                    * If data written to the standard output or an external text file
                        A. The data will be organized as a dictionary, with neighborhood groups as the keys (string) and 
                           the total number of listings in that neighborhood as the value (integer). The data will be 
                           written to the standard output
              III. Python Libraries that will help with the transformation.
                   * Pandas - this will help with data organization. Instead of having the output on a standard terminal, 
                     we’re planning on using Pandas Dataframe to construct our result.
                     Altair - this library will help us with data visualization. For this specific function we can have a 
                     pie chart, showing the total number of listings of each neighborhood group.
                   * These libraries are needed for our output because we want to be able to represent our data 
                     effectively.

            * Draft the signatures and docstrings of the designed classes/methods/functions
	      ```
              The function takes in a csv file and counts how many Airbnb listings are in each neighborhood group
              Input: filename (csv file)
              Returns: Dictionary - keys: Neighborhood group name (string)
			values: total listings (integer)
              ```

total_listings_in_neighborhood(filename) return dictionary
No imports needed for this function
air_bnb.csv

	def average_neighborhood_info(filename) - Carlo Capuz
Calculates the average price, availability, number of nights, and number of reviews.
This method utilizes the accumulation pattern to organize and construct its result.
What’s the input?
Where does it come from?
The input comes from an argument passed in by the caller of this method/function
How is the data organized and represented? 
The data is organized by compiling all the required data. Once compiled, it will take the average of those data, then it stores it in a list.
What's the output? 
If a return value: 
The data type of the return value is a dictionary, where the keys are strings representing the neighborhood and the values are lists of average price and number of reviews.
There will be no other methods that will take the output of this method for their input.
If data written to the standard output or an external text file
The data will be represented as a dictionary, where it’s organized by the average values of each neighborhood. The data will be written to the standard output.
What other Python library module/class/method/function  will help with transformation? 
Pandas - This library will help us represent data properly. Instead of having the output in a terminal, we’re thinking of using pandas and jupyter notebook to represent our result.
Altair - this library will help with data visualization. We’re planning on creating a bar graph showing the differences of average of each neighborhood.
It’s needed on our output because it’s more organized and helpful with data representation and visualization.
Draft the signatures and docstrings of the designed classes/methods/functions
```
The function calculates the average price, average number of reviews, and average availability per year of the listings of each neighborhood.
Input: filename - csv file that contains the Airbnb listings information
Output: Dictionary - keys (string) - neighborhood and the values (integer) - average number of reviews, price, and availability of listings in that neighborhood
```
average_neighborhood_info, filename, and dictionary
No imports needed
Air_bnb.csv
