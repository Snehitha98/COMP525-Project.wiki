### NYCListings : NYC Airbnb Listings data transformation
### Snehitha Mamidi and Carlo Capuz
### April 27,2020
## Objectives - Snehitha Mamidi
1. Read data from a csv file containing Airbnb listings and sorts the data based on neighborhood group and also sorts based on number of reviews for each neighborhood group. Calculates unique neighborhood group which has the maximum number of reviews and displays output as listings info which has maximum number of reviews and results in form of dictionary.
2. Sorts the data based on the room type and calculates the average price of each room type and produces the result as a dictionary.
3. Read data from csv file and sorts the data based on neighborhood group and calculates number of listings in each neighborhood group and produces the result as a dictionary.
4. Sorts the data based on neighborhood, compiles the data and calculates the average price of each neighborhood and presents the output as a dictionary.

## Design
## Design components - Snehitha Mamidi
### About the dataset:
* The program uses dataset which contains New York City’s Airbnb listings. We acquired the dataset through a website called Kaggle. The dataset contains information like id, name, host name, host id, neighborhood group, neighborhood, latitude, longitude, room type, price, number of reviews, minimum number of nights, reviews per month, availability.
* The dataset is collected from a website called Inside Airbnb - an independent, non-commercial open source data tool.
* source : https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data#AB_NYC_2019.csv
### Understanding the csv file:
* The input is a csv file, which contains strings separated by commas. The first line has the column headings. Remaining lines has the data which is related to Airbnb. Each line corresponds to a spreadsheet row and has comma (,) as delimiter between the row cells.
### About the modules of program:
There are two modules in problems folder which are in project directory in comp525 directory.
* snehitha.py
* carlo.py
### Description about snehitha.py module:
**Introduction to class:**
* snehitha.py module contains class named  NYCAirbnbListing which is used to transform the data from the dataset.
* This class is used to implement the two methods.They are:
     1. highest_reviewed_listing()
     2. average_price_by_room_type()
* Both the methods take the dataset as the input and do transformations based on the user preference.

_Docstring for class:_
```
class NYCAirbnbListings():
    """
    Contains functions that transforms data from the Airbnb dataset.
    """
```
**Method 1: highest_reviewed_listing()**
* This methods takes the csv file as input and transforms the data based on neighborhood group and maximum number of reviews. Finally it produces the result of listing’s information like name, price, neighborhood which has maximum number of reviews for each neighborhood group. 
* This method uses  three accumulation patterns and iteration over dictionaries, lists and strings, text file.
  1. First accumulation pattern is to store all the prices in a list for each neighborhood group.
  2. Second accumulation pattern is to calculate the maximum number of reviews for unique neighborhood group.
  3. Third accumulation pattern is to find the name, price and neighborhood which has maximum number of reviews 
     for each neighborhood group.
* This method returns result as a dictionary whose keys are neighborhood group and values are list of name, price, neighborhood which has maximum number of reviews of that unique neighborhood group. 
* This method writes the output to a csv file,for this we import csv.
* we used the output csv file in jupyter notebook to get the output in data frame by importing pandas.
* There are no other methods that takes this output as their input.

_Docstring:_
```
def highest_reviewed_listing(cls, filename):
        """
        The function produces the listings details of name, price,neighborhood
        which has highest number of reviews of that neighborhood group.
        Input : filename that has the name of the csv file which
                    contains Airbnb listings.
        Returns Dictionary
           keys : string - neighborhood group
           values : list - name, price, neighborhood of that neighborhood group
        """
```
**Method 2: average_price_by_room_type()**
* This method takes csv file as input and transforms the data based on room type and calculates the average price for each room type.
* This method uses two accumulation patterns and iteration over dictionaries, lists, and strings, text file.
    1. First accumulation pattern is to store all the prices in a list for each room type.
    2. Second accumulation pattern is to calculate the average price.
* We import statistics to calculate the mean for the prices of each room type.
* It returns result as a dictionary whose keys are room type and values are average price for each room type.
* This method writes the output to a csv file,for this we import csv. 
* There are no other methods that takes this output as their input.
* we used the output csv file in jupyter notebook to get the output in data frame by importing pandas and also altair package to get the bar graph between neighborhood group and average price.

_Docstring:_
```
def average_price_by_room_type(cls, filename):
        """
        Calculates the average price of room type of each neighborhood group.
        Input : filename that has the name of the csv file which
                    contains Airbnb listings.
        Returns Dictionary
           keys : string – room type
           values : integer - average price
        """
```
### Description about carlo.py module:
**Introduction to class:**
* carlo.py module contains class named  NYCAirbnbListing which is used to transform the data from the dataset.
* This class is used to implement the two methods.They are:
     1. total_listings_in_neighborhood_group()
     2. average_neighborhood_price()
* Both the methods take the dataset as the input and do transformations based on the user preference.

_Docstring for class:_
```
class NYCAirbnbListings():
    """
    Contains functions that transforms data from the Airbnb dataset.
    """
```
**Method 1 :total_listings_in_neighborhood_group()**
* This method takes csv file as input and calculates the total number of listings in neighborhood group.
* This method uses accumulation pattern and iteration over dictionary.
* This method writes the output to a csv file,for this we import csv. 
* It returns result as a dictionary whose keys are neighborhood group and values are number of listings for that neighborhood group.
* There are no other methods that takes this output as their input.
* we used the output csv file in jupyter notebook to get the output in data frame by importing pandas and also altair package to get the bar graph between neighbourhood group and total listings..

_Docstring:_
```
def  total_listings_in_neighborhood_group(cls, filename):
        """
        The function takes in a csv file and counts how many Airbnb 
        listings are in each neighborhood group
        Input : filename (csv file)
        Returns Dictionary
           keys : Neighborhood group name (string)
           values : total listings (integer)
        """
```
**Method 2: average_neighborhood_price()**
* This method takes csv file as input and transforms the data based on neighborhood and calculates the average price of each neighborhood.
* This method uses two accumulation patterns and iteration over text file, dictionaries, and lists.
    1. First accumulation pattern is to store all the prices in a list of each neighborhood.
    2. Second accumulation pattern is to calculate average price for that neighborhood.
* We import statistics to calculate mean of the prices of each neighborhood.
* This method writes the output to a csv file,for this we import csv. 
* It returns the result as a dictionary whose keys are neighborhood and values are average price of listings in that particular neighborhood.
* There are no other methods that takes this output as their input.
* we used the output csv file in jupyter notebook to get the output in data frame by importing pandas and also altair package to get the bar graph between neighborhood and average price.

_Docstring:_
```
def  average_neighborhood_price(cls, filename):
        """
        The function takes in a csv file and counts how many Airbnb 
        listings are in each neighborhood group
        Input : filename - csv file that contains the Airbnb listings information
        Returns Dictionary
           keys : (string) - neighborhood
           values : (integer) - average price of listings in that 
                         neighborhood

        """
```
## Functional Diagram and Data Flow - Carlo Capuz
![Functional Diagram and Data Flow](https://docs.google.com/drawings/d/e/2PACX-1vTDVGHiiWcVhFhrpbAT4MWk9CP9uQP3x3zzFYmesWC_INyHfmwgZImPfsJhubpHzNcCxQDDlGOVmaj_/pub?w=1426&h=585)
## Testing and Usage - Snehitha Mamidi
**Test Cases** 
* highest_reviewed_listing()
   1. testcase1 has csv file with one entry named listing1.csv which is obtained from the original air_bnb.csv.
       ```
       filename = 'listing1.csv'
       expected_result = {
           '"Brooklyn"': ['"Clean & quiet apt home by the park"',
                          '149', '"Kensington"']
        }
        actual_result = NYCAirbnbListings.highest_reviewed_listing(filename)
        print(f'highest reviewed listing in {filename}')
        print(f'Actual: {actual_result}')
        print(f'Expected: {expected_result}')
       
       ```
   2. testcase2 has csv file with five entries named listing2.csv which is obtained from the original air_bnb.csv.
      ```
      filename = 'listing2.csv'
      expected_result = {
           '"Manhattan"': ['"Skylit Midtown Castle"', '225', '"Midtown"'],
           '"Brooklyn"': ['"Cozy Entire Floor of Brownstone"',
                          '89', '"Clinton Hill"']
       }
       actual_result = NYCAirbnbListings.highest_reviewed_listing(filename)
       print(f'highest reviewed listing in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
      ```
   3. testcase3 has csv file with multiple entries named air_bnb.csv.
      ```
      filename = 'air_bnb.csv'
      expected_result = {
          '"Staten Island"': ['"D Private Che@p Room 2 Explore NYC"',
                              '36', '"Tompkinsville"'],
          '"Manhattan"': ['"Great Bedroom in Manhattan"', '49', '"Harlem"'],
          '"Brooklyn"': ['"Private brownstone studio Brooklyn"',
                         '160', '"Park Slope"'],
          '"Bronx"': ['"Cozy Private Bedroom"', '53', '"Mott Haven"'],
          '"Queens"': ['"Room near JFK Queen Bed"', '47', '"Jamaica"']
       }
       actual_result = NYCAirbnbListings.highest_reviewed_listing(filename)
       print(f'highest reviewed listing in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
      ```
   4. testcase4 produces the info of highest reviewed one of the neighborhood group ‘Manhattan’ in the csv file air_bnb.csv.
      ```
      filename = 'air_bnb.csv'
      expected_result = ['"Great Bedroom in Manhattan"', '49', '"Harlem"']
      actual_result = NYCAirbnbListings.highest_reviewed_listing(filename)
      actual_result = actual_result['"Manhattan"']
      print(f'highest reviewed listing for Manhattan in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```

   5. Alternate way to test : Using Excel 

          1. Use Sort to sort the data based on neighborhood group.
          2. Use MAX function to find the highest reviewed listing of unique neighborhood group.       
* average_price_by_room_type()
   1. testcase1 has csv file with one entry named avgprice1.csv which is obtained from the original air_bnb.csv.
       ```
       filename = 'avgprice1.csv'
       expected_result = {'"Private room"': 149}
       actual_result = NYCAirbnbListings.average_price_by_room_type(filename)
       print(f'average price by room type in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
       
       ```
   2. testcase2 has csv file with five entries named avgprice2.csv which is obtained from the original air_bnb.csv.
      ```
      filename = 'avgprice2.csv'
      expected_result = {
          '"Private room"': 149.5,
          '"Entire home/apt"': 131.33
       }
       actual_result = NYCAirbnbListings.average_price_by_room_type(filename)
       print(f'average price by room type in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
      ```
   3. testcase3 has csv file with multiple entries named air_bnb.csv.
      ```
      filename = 'air_bnb.csv'
      expected_result = {
           '"Private room"': 89.78,
           '"Entire home/apt"': 211.79,
           '"Shared room"': 70.13
      }
      actual_result = NYCAirbnbListings.average_price_by_room_type(filename)
      print(f'average price by room type in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```
   4. testcase4 displays the average price of the room type ‘Private room’ in the csv file air_bnb
      ```
      filename = 'air_bnb.csv'
      expected_result = 89.78
      actual_result = NYCAirbnbListings.average_price_by_room_type(filename)
      actual_result = actual_result['"Private room"']
      print(f'average price of Private room in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```

   5. Alternate way to test : Using Excel 

          1. Use Sort to sort the data based on room type 
          2. Use AVERAGE function to calculate the average price of each room type.
* total_listings_in_neighborhood_group()
   1. testcase1 has csv file with one entry named air_bnb_1_data.csv which is obtained from the original air_bnb.csv.
       ```
       filename = 'air_bnb_1_data.csv'
       expected_result = {'Manhattan': 1}
       actual_result = NYCAirbnbListings.total_listings_in_neighborhood_group(filename)
       print(f'total listings in neighborhood group in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
       
       ```
   2. testcase2 has csv file with five entries named air_bnb_25_data.csv which is obtained from the original air_bnb.csv.
      ```
      filename = 'air_bnb_25_data.csv'
      expected_result = {'Brooklyn': 12, 'Manhattan': 13}
       actual_result = NYCAirbnbListings.total_listings_in_neighborhood_group(filename)
       print(f'total listings in neighborhood group in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
      ```
   3. testcase3 has csv file with multiple entries named air_bnb.csv.
      ```
      filename = 'air_bnb.csv'
      expected_result = {
           '"Brooklyn"': 20104, '"Manhattan"': 21661, 
           '"Queens"': 5666, '"Staten    Island"': 373, '"Bronx"': 1091
      }
      actual_result = NYCAirbnbListings.total_listings_in_neighborhood_group(filename)
      print(f'total listings in neighborhood group in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```
   4. Alternate way to test : Using Excel 

          1. Use COUNTIF() to count the neighborhood groups.
* average_neighborhood_price()
   1. testcase1 has csv file with one entry named air_bnb_1_data.csv which is obtained from the original air_bnb.csv.
       ```
       filename = 'air_bnb_1_data.csv'
       expected_result = {'Midtown': 225}
       actual_result = NYCAirbnbListings.average_neighborhood_price(filename)
       print(f'average price by neighborhood in {filename}')
       print(f'Actual: {actual_result}')
       print(f'Expected: {expected_result}')
       
       ```
   2. testcase2 has csv file with five entries named air_bnb_25_data.csv which is obtained from the original air_bnb.csv.
      ```
      filename = 'air_bnb_25_data.csv'
      expected_result = {
          Kensington': 149, 'Midtown': 225, 'Harlem': 150, 'Clinton Hill': 89, 
          'East Harlem': 135, 'Murray Hill': 200, 'Bedford-Stuyvesant': 90, 
          "Hell's Kitchen": 82, 'Upper West Side': 99.67, 'Chinatown': 150, 
          'South Slope': 89, 'West Village': 120, 'Williamsburg': 219.5, 
          'Fort Greene': 215, 'Chelsea': 140, 'Crown Heights': 99, 'Park Slope': 106.67
      }
      actual_result = NYCAirbnbListings.average_neighborhood_price(filename)
      print(f'average price by neighborhood in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```
   3. testcase3 has csv file with multiple entries named air_bnb.csv.
      ```
      filename = 'air_bnb.csv'
      expected_result = {
          '"Kensington"': 92.89, '"Midtown"': 282.72, '"Harlem"': 118.97, '"Clinton Hill"': 181.89, '"East 
          Harlem"': 133.2, '"Murray Hill"': 220.96, '"Bedford-Stuyvesant"': 107.68, '"Hell\'s Kitchen"': 204.79, 
          '"Upper West Side"': 210.92, '"Chinatown"': 161.5, '"South Slope"': 146.73, '"West Village"': 267.68, 
          '"Williamsburg"': 143.8, '"Fort Greene"': 151.37, '"Chelsea"': 249.74, '"Crown Heights"': 112.48, 
          '"Park Slope"': 176.31, '"Windsor Terrace"': 138.99, '"Inwood"': 88.9, '"East Village"': 186.08, 
          '"Greenpoint"': 144.82, '"Bushwick"': 84.8, '"Flatbush"': 92.21, '"Lower East Side"': 186.31, 
          '"Prospect-Lefferts Gardens"': 110.4, '"Long Island City"': 127.47, '"Kips Bay"': 202.41, '"SoHo"': 
          287.1, '"Upper East Side"': 188.95, '"Prospect Heights"': 173.37, '"Washington Heights"': 89.61, 
          '"Woodside"': 85.1, '"Brooklyn Heights"': 209.06, '"Carroll Gardens"': 175.91, '"Gowanus"': 158.8, 
          '"Flatlands"': 126.43, '"Cobble Hill"': 211.93, '"Flushing"': 93.51, '"Boerum Hill"': 176.14, 
          '"Sunnyside"': 84.87, '"DUMBO"': 196.31, '"St. George"': 118.15, '"Highbridge"': 71.11, '"Financial 
          District"': 225.49, '"Ridgewood"': 77.18, '"Morningside Heights"': 114.78, '"Jamaica"': 95.77, 
          '"Middle Village"': 109.58, '"NoHo"': 295.72, '"Ditmars Steinway"': 95.03, '"Flatiron District"': 
          341.93, '"Roosevelt Island"': 113.26, '"Greenwich Village"': 263.41, '"Little Italy"': 222.07, '"East 
          Flatbush"': 104.22, '"Tompkinsville"': 76.19, '"Astoria"': 117.19, '"Clason Point"': 112.76, 
          '"Eastchester"': 141.69, '"Kingsbridge"': 77.93, '"Two Bridges"': 127.07, '"Queens Village"': 83.93, 
          '"Rockaway Beach"': 132.18, '"Forest Hills"': 121.62, '"Nolita"': 230.14, '"Woodlawn"': 60.09, 
          '"University Heights"': 69.57, '"Gravesend"': 79.01, '"Gramercy"': 222.75, '"Allerton"': 87.6, '"East 
          New York"': 85.43, '"Theater District"': 248.01, '"Concourse Village"': 73.78, '"Sheepshead Bay"': 
          105.77, '"Emerson Hill"': 68.2, '"Fort Hamilton"': 93.82, '"Bensonhurst"': 75.79, '"Tribeca"': 490.64, 
          '"Shore Acres"': 152.71, '"Sunset Park"': 113.04, '"Concourse"': 86.18, '"Elmhurst"': 80.46, 
          '"Brighton Beach"': 131.93, '"Jackson Heights"': 80.9, '"Cypress Hills"': 128.9, '"St. Albans"': 
          100.83, '"Arrochar"': 115, '"Rego Park"': 83.88, '"Wakefield"': 85.58, '"Clifton"': 84.93, '"Bay 
          Ridge"': 144.43, '"Graniteville"': 68.67, '"Spuyten Duyvil"': 154.75, '"Stapleton"': 98.96, 
          '"Briarwood"': 105.88, '"Ozone Park"': 85.27, '"Columbia St"': 162.95, '"Vinegar Hill"': 187.18, 
          '"Mott Haven"': 88.92, '"Longwood"': 91.92, '"Canarsie"': 104.37, '"Battery Park City"': 367.56, 
          '"Civic Center"': 191.94, '"East Elmhurst"': 81.18, '"New Springville"': 76, '"Morris Heights"': 
          76.94, '"Arverne"': 171.78, '"Cambria Heights"': 81.73, '"Tottenville"': 144.86, '"Mariners Harbor"': 
          94.62, '"Concord"': 58.19, '"Borough Park"': 63.07, '"Bayside"': 157.95, '"Downtown Brooklyn"': 
          150.35, '"Port Morris"': 79.89, '"Fieldston"': 75.08, '"Kew Gardens"': 88.38, '"Midwood"': 80.34, 
          '"College Point"': 88, '"Mount Eden"': 58.5, '"City Island"': 173, '"Glendale"': 90.8, '"Port 
          Richmond"': 90.11, '"Red Hook"': 143.46, '"Richmond Hill"': 87.12, '"Bellerose"': 99.36, '"Maspeth"': 
          83.65, '"Williamsbridge"': 96.75, '"Soundview"': 53.47, '"Woodhaven"': 67.17, '"Woodrow"': 700, '"Co- 
          op City"': 77.5, '"Stuyvesant Town"': 169.11, '"Parkchester"': 69.08, '"North Riverdale"': 79.9, 
          '"Dyker Heights"': 93.42, '"Bronxdale"': 57.11, '"Sea Gate"': 487.86, '"Riverdale"': 442.09, '"Kew 
          Gardens Hills"': 112.31, '"Bay Terrace"': 142, '"Norwood"': 75.55, '"Claremont Village"': 87.46, 
          '"Whitestone"': 107.55, '"Fordham"': 69.44, '"Bayswater"': 87.47, '"Navy Yard"': 151.64, 
          '"Brownsville"': 76.46, '"Eltingville"': 141.67, '"Fresh Meadows"': 99.5, '"Mount Hope"': 77.5, 
          '"Lighthouse Hill"': 157.5, '"Springfield Gardens"': 94.24, '"Howard Beach"': 115.4, '"Belle Harbor"': 
          171.5, '"Jamaica Estates"': 182.95, '"Van Nest"': 113.82, '"Morris Park"': 69.33, '"West Brighton"': 
          80.56, '"Far Rockaway"': 165.86, '"South Ozone Park"': 82.4, '"Tremont"': 51.55, '"Corona"': 59.17, 
          '"Great Kills"': 100.6, '"Manhattan Beach"': 103.5, '"Marble Hill"': 89.17, '"Dongan Hills"': 79.43, 
          '"Castleton Corners"': 139.75, '"East Morrisania"': 85, '"Hunts Point"': 50.5, '"Neponsit"': 274.67, 
          '"Pelham Bay"': 105, '"Randall Manor"': 336, '"Throgs Neck"': 91.04, '"Todt Hill"': 169, '"West 
          Farms"': 122, '"Silver Lake"': 70, '"Morrisania"': 83.44, '"Laurelton"': 95.33, '"Grymes Hill"': 
          159.14, '"Holliswood"': 135.75, '"Pelham Gardens"': 93.61, '"Belmont"': 77.12, '"Rosedale"': 76.69, 
          '"Edgemere"': 94.73, '"New Brighton"': 101.8, '"Midland Beach"': 91.83, '"Baychester"': 75.43, 
          '"Melrose"': 83.3, '"Bergen Beach"': 106.7, '"Richmondtown"': 78, '"Howland Hook"': 100, 
          '"Schuylerville"': 69.23, '"Coney Island"': 123.71, '"New Dorp Beach"': 57.4, '"Prince\'s Bay"': 
          409.5, '"South Beach"': 89.25, '"Bath Beach"': 81.76, '"Jamaica Hills"': 132.12, '"Oakwood"': 81.2, 
          '"Castle Hill"': 63, '"Hollis"': 88.64, '"Douglaston"': 82.75, '"Huguenot"': 118.33, '"Olinville"': 
          64, '"Edenwald"': 82, '"Grant City"': 57.67, '"Westerleigh"': 71.5, '"Bay Terrace  Staten Island"': 
          102.5, '"Westchester Square"': 122.2, '"Little Neck"': 75.2, '"Fort Wadsworth"': 800, '"Rosebank"': 
          111.86, '"Unionport"': 137.14, '"Mill Basin"': 179.75, '"Arden Heights"': 67.25, '"Bull\'s Head"': 
          47.33, '"New Dorp"': 57, '"Rossville"': 75, '"Breezy Point"': 213.33, '"Willowbrook"': 249
      }           
      actual_result = NYCAirbnbListings.average_neighborhood_price(filename)
      print(f'average price by neighborhood in {filename}')
      print(f'Actual: {actual_result}')
      print(f'Expected: {expected_result}')
      ```
   4. Alternate way to test : Using Excel 

          1. Use AVERAGE() to get the average of the price
**Program Running Instructions:**

bash commands that are used to run the program:
* _To go to comp525 directory:_
  $ cd comp525    
* _To go to project sub folder:_
  $ cd project 
* _To create README:_
  $ touch README.md
* _prepare the file to commit:_ 
  $ git add README.md   
* _To commit the function with a meaningful message :_
$ git commit -m ‘commit message’
* _To check how many commits were made and files that are ready to be staged or committed:_
$ git status 
* _To execute the program :_
$ python problems/snehitha.py
* _To check styling errors :_

  $ pycodestyle problems/snehitha.py

  $ pylint problems/snehitha.py

* _prepare the file to commit:_ 
$ git add problems/snehitha.py
* _To commit the function with a meaningful message_ 
$ git commit -m ‘commit message’
* _To check how many commits were made and files that are ready to be staged or committed:_
$ git status
* _To create tests folder:_
$ mkdir tests
* _go to tests folder and create testing module:_  
$ touch test_highest_reviewed_listing.py
* _To automate testing:_ 
$ python -m unittest tests/test_highest_reviewed_listing.py
* _To check styling errors:_

  $ pycodestyle tests/test_highest_reviewed_listing.py

  $ pylint tests/test_highest_reviewed_listing.py

* _To check how many commits were made and files that are ready to be staged or committed:_
$ git status
* _prepare the file to commit:_ 
$ git add tests/test_highest_reviewed_listing.py
* _To commit the function with a meaningful message:_
$ git commit -m ‘commit message’   
* _To check how many commits were made and files that are ready to be staged or committed:_
$ git status
* _To show the remote URL:_
$ git remote -v
* _To show all the commits that are made from start to end:_ 
$ git log
* _To push all the branches to origin:_ 
$ git push origin master

Same process is repeated for all the methods.
                                                                                          
## Implementation - Carlo Capuz and Snehitha Mamidi
* GitHub repo: 2020-spring-comp-525/carlo-snehitha
* GitHub url: https://github.com/2020-spring-comp-525/carlo-snehitha

* go to comp525 directory, next to project folder and then to problems package and type below command to get pydoc documentation.
$ pydoc snehitha
```
Help on module snehitha:

NAME
    snehitha

DESCRIPTION
    snehitha.py
    Contains methods that will process the air_bnb dataset
    Snehitha Mamidi
    Created date : 4/18/2020
    updated date : 5/06/2020

CLASSES
    builtins.object
        NYCAirbnbListings
    
    class NYCAirbnbListings(builtins.object)
     |  Contains functions that transforms data from the Airbnb dataset.
     |  
     |  Class methods defined here:
     |  
     |  average_price_by_room_type(filename) from builtins.type
     |      Calculates the average price of room type of each neighborhood group.
     |      Input : filename that has the name of the csv file which
     |              contains Airbnb listings.
     |      Returns Dictionary
     |         keys : string – room type
     |         values : integer – average price
     |  
     |  highest_reviewed_listing(filename) from builtins.type
     |      The function produces the listings details of name, price,neighborhood
     |      which has highest number of reviews of that neighborhood group.
     |      Input : filename that has the name of the csv file which
     |              contains Airbnb listings.
     |      Returns Dictionary
     |         keys : string - neighborhood group
     |         values : list - name, price, neighborhood of that neighborhood group
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    main()
        Contains testing cases for the two methods of NYCAirbnbListings() class

FILE
    /home/unhmguest/Desktop/comp525/project/problems/snehitha.py
```  
$ pydoc carlo
```
Help on module carlo:

NAME
    carlo

DESCRIPTION
    carlo.py
    Contains methods that will process the air_bnb dataset
    Carlo Capuz
    Created 4/18/2020
    Updated 4/24/2020

CLASSES
    builtins.object
        NYCAirbnbListings
    
    class NYCAirbnbListings(builtins.object)
     |  Contains functions that transforms data from the Airbnb dataset.
     |  
     |  Class methods defined here:
     |  
     |  average_neighborhood_price(filename) from builtins.type
     |      The function calculates the average price of the listings of each
     |          neighborhood
     |      Input: filename - csv file that contains the Airbnb listings
     |          information
     |      Returns: Dictionary
     |          keys (string) - neighborhood
     |          values (integer) - average price of the neighborhood
     |  
     |  total_listings_in_neighborhood_group(filename) from builtins.type
     |      The function takes in a csv file and counts how many Airbnb listings
     |          are in each neighborhood group
     |      Input: filename (csv file)
     |      Returns: Dictionary
     |      keys: Neighborhood group name (string)
     |          values: total listings (integer)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    main()
        Contains testing cases for the two methods of NYCAirbnbListings() class

FILE
    /home/unhmguest/Desktop/comp525/project/problems/carlo.py

```

## **Evaluation** - Carlo Capuz
### What Works and Scope Assumptions
* All methods work and is verified for correct output
* Test modules run successfully
* All modules satisfy Pylint
* All methods write to a csv file correctly
* All notebooks render properly on GitHub
* All charts are organized and displayed properly
##### Assumptions:
* Encoding will be fine in Jupyterlab
* Transition to Jupyterlab and implementation of pandas will have no problems
* Altair visualizations run and encode properly
* Project will be completed on time
### Immediate Further Development
* Finish implementing design for average_price_by_room_type().
* Finish test module for average_price_by_room_type() and average_neighborhood_price().
* Once output is verified to be correct, change the output to write to a csv file so we can use pandas DataFrame to be able to represent data effectively.
* Use the Altair package to visualize data.