## Functional Diagram and Data Flow - Carlo Capuz
![Functional Diagram and Data Flow](https://docs.google.com/drawings/d/e/2PACX-1vTDVGHiiWcVhFhrpbAT4MWk9CP9uQP3x3zzFYmesWC_INyHfmwgZImPfsJhubpHzNcCxQDDlGOVmaj_/pub?w=1426&h=585)
## Implementation - Carlo Capuz and Snehitha Mamidi
* GitHub repo: 2020-spring-comp-525/carlo-snehitha
* GitHub url: https://github.com/2020-spring-comp-525/carlo-snehitha
```
$pydoc snehitha
Help on module snehitha:
NAME
	snehitha
DESCRIPTION
	snehitha.py
	Contains methods that will process the air_bnb dataset
	Snehitha Mamidi
	Created date : 4/18/2020
	updated date : 4/25/2020
CLASSES
	builtins.object
        NYCAirbnbListings
	class NYCAirbnbListings(builtins.object)
 	|  Contains functions that transforms data from the Airbnb dataset.
 	| 
 	|  Class methods defined here:
 	| 
 	|  average_price_by_room_type(filename) from builtins.type
 	|  	Calculates the average price of room type of each neighborhood group.
 	|  	Input : filename that has the name of the csv file which
 	|          	contains Airbnb listings.
     |      Returns Dictionary
 	|     	keys : string – room type
 	|     	values : integer - average price
 	| 
 	|  highest_reviewed_listing(filename) from builtins.type
 	|  	The function produces the listings details of name, price,neighborhood
 	|  	which has highest number of reviews of that neighborhood group.
 	|  	Input : filename that has the name of the csv file which
 	|          	contains Airbnb listings.
 	|  	Returns Dictionary
 	|     	keys : string - neighborhood group
 	|     	values : list - name, price, neighborhood of that neighborhood group
 	| 
 	|  ----------------------------------------------------------------------
 	|  Data descriptors defined here:
 	| 
 	|  __dict__
 	|  	dictionary for instance variables (if defined)
 	| 
 	|  __weakref__
 	|  	list of weak references to the object (if defined)
 
FUNCTIONS
	main()
    	Contains testing cases for the two methods of NYCAirbnbListings() class
FILE
    /home/unhmguest/Desktop/comp525/pp/problems/snehitha.py

$pydoc carlo
Help on module carlo:
 NAME
	carlo
DESCRIPTION
	carlo.py
	Contains methods that will process the air_bnb dataset
	Carlo Capuz
	Created 4/18/2020
CLASSES
	builtins.object
        NYCAirbnbListings
	class NYCAirbnbListings(builtins.object)
 	|  Contains functions that transform data from the Airbnb dataset.
 	| 
 	|  Class methods defined here:
 	| 
 	|  average_neighborhood_info(filename) from builtins.type
 	|  	The function calculates the average price, average number of reviews,
 	|      	and average availability per year of the listings of each
 	|      	neighborhood
 	|      Input: filename - csv file that contains the Airbnb listings
 	|      	information
 	|  	Returns: Dictionary
 	|      	keys (string) - neighborhood
 	|      	values (integer) - average number of reviews, price,
 	|       	   and availability of listings in that neighborhood
 	| 
 	|  total_listings_in_neighborhood_group(filename) from builtins.type
 	|  	The function takes in a csv file and counts how many Airbnb listings
 	|      	are in each neighborhood group
 	|  	Input: filename (csv file)
 	|  	Returns: Dictionary
 	|  	keys: Neighborhood group name (string)
 	|      	values: total listings (integer)
 	| 
 	|  ----------------------------------------------------------------------
 	|  Data descriptors defined here:
 	| 
 	|  __dict__
 	|  	dictionary for instance variables (if defined)
 	| 
 	|  __weakref__
 	|  	list of weak references to the object (if defined)
FUNCTIONS
	main()
    	Contains testing cases for the two methods of NYCAirbnbListings() class
FILE
    /home/unhmguest/Desktop/comp525/pp/problems/carlo.py
```

## **Evaluation** - Carlo Capuz
### What Works and Scope Assumptions
* Every method works and is verified for correct output
* Test modules run successfully
##### Assumptions:
* Encoding will be fine in Jupyterlab
* Implementation of the 5th method will go/run smoothly
* Transition to Jupyterlab and implementation of pandas will have no problems
* Project will be completed on time
### Immediate Further Development
* Finish implementing design for average_price_by_room_type().
* Finish test module for average_price_by_room_type() and average_neighborhood_price().
* Design and implement a fifth method called write_to_csv()
* Once output is verified to be correct, change the output to write to a csv file so we can use pandas DataFrame to be able to represent data effectively.
* Use the Altair package to visualize data.
