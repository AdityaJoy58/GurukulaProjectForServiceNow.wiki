Welcome to the GurukulaProjectForServiceNow wiki!

This Wiki tells How to Test Gurukula application with Selenium Automated Framework Tests. 

**Test cases covered with Automation:**
1) Verify Login with Invalid Credentials
2) Verify Login with Valid Credentials
3) Verify Logout works as expected
4) Verify Register a New User
5) Verify Create Branch Funtionality
6) Verify Search Branch(with Branch Name & Branch Code) Funtionality
7) Verify Edit Branch Funtionality
8) Verify Delete Branch Funtionality
9) Verify Create Staff Funtionality
10) Verify Search Staff(With Staff Name & Staff Related Branch Name) Funtionality
11) Verify Edit Staff Funtionality
12) Verify Delete Staff Funtionality

**Test Cases not working(Issues with Application):**
1) Registration Not working 
2) When Searched staff with Staff name, In the searched results, Branch Name not shown
3) When Searched staff with branch name, No Results show up
4) Sometimes, the application hangs and nothing works

**I have added Automation only major functionalities. More Test cases which can be covered with Automation but due to timelines(for me), I have added only major functionalities. More can be found below:**

1) Verify View option for created Branch 
2) Verify View option for created Staff
3) Verify Pagination for Branches and Staffs
4) Verify Edit Account Settings works as Expected
5) Verify click on Branch ID leads to View Branch page
6) Verify click on Staff ID leads to View Staff page 
7) Text Field validations when Creating/Editing a Branch
8) Text Field validations when Creating/Editing a Staff


### Softwares/Tools Used: 
1) Eclipse IDE
2) Java (JavaSE-1.8)
3) Selenium Webdriver (sele****nium-server-standalone-2.53.0.jar)
4) TestNG (testng.jar)

### Hardware:
Mac OS EICaptain

### How to Run the Tests Individually:

1) From Eclipse IDE, Make sure that TestNG plugin is added, Firefox is installed(because this tests are run on Firefox). 
2) Right click on the Test which are located in //ServiceNowProject/src/com/servicenow/Tests/
3) Run As TestNG Test
4) You will see that all the Test methods in the Test class are executed

### How to Run as a Test Suite:

1) There is a testing.xml file in the root folder //ServiceNowProject/src
2) Right click on the file
3) Run As TestNG Suite

### **How to Check the Results when run by either means:**

1) Go to test-output folder located in root folder //ServiceNowProject/
2) Open testng-results.xml 
3) Verify the Results

Framework:
1) BaseFramework
2) Helpers
3) PageElements
4) Tests
5) testng.xml

**BaseFramework:**
The Heart of the Framework. This is where the execution starts. By Default, I am going with FireFox Webdriver. We can make it big to run on different browsers by passing them as parameters through xml.The Base Framework class has 2 methods: setUp & teardown which run for every Test method before & After Respectively. I am opening up the url where my application is hosted.

**Helpers:**
These are the files where all the functions for application actions and input data are present. There is a constructor where the driver is passed from a test script. For Every function, Verifying elements with Assert Statements wherever required and performing actions as required.

**PageElements:**
All the XPaths or Element Locators present in this file. These elements are accessed in the helpers file with the PageElements class names. All the Elements are static to make easy accessible.

**Tests:**
All the Functionality of the application starts here. In Test classes only calling to helper methods are only visible to have good readability of the code.For Every Test Method, Priority & Group name is given with TestNG annotations. Log statements are written wherever applicable.

**testng.xml:**
This file is available to run all the test cases/based on some category on a single go. In this file, We have to write all the test class names that you want them to run and group name to run should be given so that all the tests are run based on group.