**Product Name**: A Game of Platforms

**Team Members**: Bryce Matsuda, Caleb Piekstra, Max Robinson

### Setup Information ###

1. No setup required.

### Tests ###
**Test Case Number**: O1-3-00

**Authors**: Bryce Matsuda, Caleb Piekstra, Max Robinson

**Name**: "The interface does things to the graph!"

**Purpose**: When successful, this test demonstrates that the user can see a generated graph of multiple release counts across time for all selected and supported platforms. Supported platforms have a check-box next to them. The test also demonstrates that the user can see the user interface and use it to change what data is displayed on the graph.

**Precondition**: You have a computer that is turned on and has an active connection to a network with access to the internet.  A web browser is installed on the computer.

**Steps**: 

1. Open your browser of choice.
2. From the browser, navigate to [Here](https://github.com/brycematsuda/cs441-data-project) and click the "download zip" button.
3. Extract the zip into an accessible folder. 
4. Navigate into the new cs441-data-project-master folder that was created in unzipping the project. 
5. Open the index.html page. The page should open in your default browser.
   5a) If your default browser is not chrome (Shame On You) copy the full url in the address bar, open chrome, and paste the address into the address bar. 
6. The page should display the AGOP product, which follows the post conditions below. 


**Postcondition**: The browser displays a page containing a single area graph containing unique areas of number of releases for platforms across time. These areas shown in the graph should represent unique platforms as indicated in the graph's legend. The areas on the graph should have some level of transparency, allowing for other areas to be seen through them somewhat. There should also be user interface elements shown. The UI has check-boxes that allow the user to select which platforms have their data displayed in the area graph. If a platform is checked, it should appear on the graph. If a platform is not checked, it should not appear on the graph. There should also be start and end year fields. The arrow buttons on either side of these fields will increase or decrease the year by 1. Right arrow increments and left arrow decrements. There is a minimum year of 2005 and a maximum year of 2015. The start year can never be larger than the end year.

***Notes***: 

1. If the start and end year are the same, the graph will display dots showing the singular values for each selected platform for that year.
2. If all platforms are deselected, the last platform to be deselected will still be shown on the graph, for the user chosen interval.