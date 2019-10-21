## Important Decisions We Made for PPA1

### Main Menu

This class is mostly for us to have one central location to run the application. As a result, MainMenu calls the 4 function instances to start their portion of functionality based on what the user selected as their option. It also has the lowest coverage out of all the files because it deals the most with printing information to the Command Line and because it has some functions that simply delegate to the other Java classes, which are more fully tested.

### Body Mass Index
Height is usually expressed with prime (′) and double prime (″) marks as outlined [here](https://www.chicagomanualofstyle.org/book/ed17/part2/ch10/psec066.html) but since these are not easily accessible on a standard keyboard, we opted to use quote (') and double quote (") keys to express inches and feet respectively.

### Retirement

In the Retirement function implementation, we came to the conclusion that because no limit was stated, the percentage saved can be anything form 0 to 100%. Although 0 is considered a valid input, this just means that nothing ever gets saved towards retirement and therefore the savings goal will never be met. The calculation for retirement is found by assuming the employer **always** contributes 35% of whatever the user is saving per year, meaning 35% of Annual Salary * Percentage saved. Since this is dealing with money, the results and input are rounded to 2 digits when applicable.

### Shortest Distance

Although the assignment states to not use any other third party library functions when calculating the distance between 2 points, after asking Dr. Williams, we have been given permission to use the **round** function in the Math library. The main concern about not using third party libraries was because Dr. Williams didn't want students to use a **distance** function. As a result, we decided to use the rounding function to deal with the floating point errors that will occur when dealing with numbers not perfectly representable in computers. 


## Important Decisions We Made for PPA2

### Mocking

When it came to Mocking portions of the codebase for testing, like the Database and HTTP related functionalities, we ended up using Mockito. Although there were other options available, we found that Mockito works with Junit5 easily with the required imports and was easy to add as a dependency for our project in the pom.xml file. The Mock tests follow a similar format. We always create a Mock Object (where 1 is required according to the assignment) and at least 1 Stub (again, 1 is required) to get the tests to work properly. Mockito has mock objects act as if there are no methods, so we can only check if a specific function of a mock was called or stub that function to return a specified result. In our tests, we use both approaches. When it comes to verification, we check to see if a specific function was called a number of times (generally once). We often create stub functions so that when the database is called, we return either another mock object or it returns the expected result. 

### HTTP Server

We created a separate Server file that creates a ServerSocket on localhost, specifically port 5000. Because we need to be listening to HTTP requests while the program is running on the command line, we create a thread that handles all of the requests. This lets the main program run without any interrupts or hanging while the side thread deals with the web requests. When the main program exists, we forcibly close the server connection. If a request is sent, we respond with JSON specifically rather than HTML that way we can test these functions easier.

Example links are provided in the README, but anything related to the Shortest Distance function must be on `localhost:5000/distance` and anything related to the Body Mass Index function must be on `localhost:5000/bmi`. POST requests then send the specified parameters in the Params section of Postman (i.e., in the link itself). Some input validation is performed on the URL used, but it is not full-proof. Input validation is still performed on the parameters sent in the POST requests though.
