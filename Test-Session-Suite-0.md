**Product Name**: A Game of Platforms

**Team Members**: Bryce Matsuda, Caleb Piekstra, Max Robinson

### Setup Information ###

1. Go to https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?hl=en-US and  click the free button in the upper right hand corner 
2. Click add in the pop up window. 

### Tests ###
**Test Case Number**: O1-0-00

**Author**: Max Robinson

**Name**: "Can you get it?"

**Purpose**: When Successful, this test demonstrates that the user can make a query to the data base and receive data back in JSON form.

**Precondition**: The computer is turned on and has an active connection to a network and internet access. The Google Chrome Browser is installed on the computer. The Google Chrome Browser also has the "JSON Formatter" extension installed.

**Steps**: 

1. Open the Google Chrome Browser. 
2. From the browser, visit: http://www.giantbomb.com/api/games/?api_key=6e7f0d15a9a9c8651b66bed32ce079b47985a5c4&format=json&offset=0&field_list=name,original_release_date,platforms&sort=name:asc. The browser should display: 

![JSON form response for the first few results from database](http://i.imgur.com/5f9zWxW.png)


**Postcondition**: The browser displays a page with a server response in JSON. There should be 100 results showing each in the format in the image shown above. Affirm that they are in alphabetical order. 

***

**Test Case Number**: O1-0-01

**Author**: Caleb Piekstra 

**Name**: "The Refinery"

**Purpose**: When successful, this test demonstrates that the user can view the refined, nicer version than the JSON with a listing of games including their platforms and release dates.

**Precondition**: The computer is turned on and has an active connection to a network with internet access. A modern web browser (i.e. Google Chrome) is installed on the computer.

**Steps**:

1. Open your web browser of choice.
2. In the browser URL search bar, enter: http://embed.plnkr.co/VsJRHaVcRKkWM6qJS2Wb/preview
The browser should (this could take a little while to populate) display:
![](http://i.imgur.com/Vkd8l8W.png)

**Postcondition**: The browser displays a page with a numbered list of games from a server response.  Each number shows a game's name, release date, and platforms. There should be 100 results showing each in the format in the image shown above. Affirm that they are in alphabetical order. 


***


**Test Case Number**: O1-0-02

**Author**: Bryce Matsuda

**Name**: "Google (Not Metroid) Fusion"

**Purpose**: When successful, this test demonstrates that the user can reach the public data repository necessary for the visualization.

**Precondition**: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer. 

**Steps**:

1. Open the Google Chrome Browser.
2. In the browser, be sure you are logged out of all Gmail accounts that are not your University of Portland email (i.e. myname15@up.edu) account.
3. If you are not already logged in to your University of Portland email account, sign in at https://pilots.up.edu/ and click the "Link to Email" button located near the top left of the page and indicated by the red arrow in the following picture.
![Email Button](http://i.imgur.com/8QSsNnL.png)
4. From the browser, visit: https://www.google.com/fusiontables/data?docid=18_Sk81gSN7cDVIFklkGuwiJpJXYAel0o8OQFOxZq#rows:id=1. The browser should display: 

![Fusion Tables](http://i.imgur.com/tdPoZfk.png)

**Postcondition**: The browser displays the Google Fusion Table storing the sample data used for the product. Affirm that there are 13 columns of 100 rows of data. The first row is "!Sqrsxz!, 1996-12-31 00:00:00, PC". The last row is "101-in-1 Sports Party Megamix, 2011-01-11 00:00:00, Wii".