## Important Decisions We Made

### Main Menu

This class is mostly for us to have one central location to run the application. As a result, MainMenu calls the 4 function instances to start their portion of functionality based on what the user selected as their option. It also has the lowest coverage out of all the files because it deals the most with printing information to the Command Line and because it has some functions that simply delegate to the other Java classes, which are more fully tested.

### Body Mass Index
Height is usually expressed with prime (′) and double prime (″) marks as outlined [here](https://www.chicagomanualofstyle.org/book/ed17/part2/ch10/psec066.html) but since these are not easily accessible on a standard keyboard, we opted to use quote (') and double quote (") keys to express inches and feet respectively.

### Retirement

In the Retirement function implementation, we came to the conclusion that because no limit was stated, the percentage saved can be anything form 0 to 100%. Although 0 is considered a valid input, this just means that nothing ever gets saved towards retirement and therefore the savings goal will never be met. The calculation for retirement is found by assuming the employer **always** contributes 35% of whatever the user is saving per year, meaning 35% of Annual Salary * Percentage saved. Since this is dealing with money, the results and input are rounded to 2 digits when applicable.

### Shortest Distance

Although the assignment states to not use any other third party library functions when calculating the distance between 2 points, after asking Dr. Williams, we have been given permission to use the **round** function in the Math library. The main concern about not using third party libraries was because Dr. Williams didn't want students to use a **distance** function. As a result, we decided to use the rounding function to deal with the floating point errors that will occur when dealing with numbers not perfectly representable in computers. 
