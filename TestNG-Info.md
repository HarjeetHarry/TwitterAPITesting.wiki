TestNG : TestNG is Test Automation Framework, which used to manage and execute the Test Cases.
How TestNG help in Automation Testing. Why TestNG?
Test Execution Report Generation.
Batch Test Execution.
Execute Specific Tests only.
SetUp and Execute Test Pre-Requisites.
Easy to Code Test Cases, TestNG used own Validators.
TestNG: Test Introduction
 ➤ ➤ ➤ ➤ ➤ ➤
Great Exception Handling.
Test Parallel Execution.
Test Order Execution.
Easy to Automate DataDriven Test Cases. Support Command Line Test Execution. Easy to Integrate with Jenkins.


➤
➤
➤ ➤
TestNG Annotations : Test Annotations are attached with the Java Methods or your test code business logic methods.
Annotations in TestNG are lines of code that can control how the method below them will be executed.
TestNG annotations preceded by @ symbol. List of TestNG annotations and their use.
 TestNG: Test Introduction
 ➤
➤
➤
➤
➤
@BeforeSuite: The annotated method will be run before all tests in this suite have run.
@AfterSuite: The annotated method will be run after all tests in this suite have run.
@BeforeTest: The annotated method will be run before any test method belonging to the classes inside the <test> tag is run.
@AfterTest: The annotated method will be run after all the test methods belonging to the classes inside the <test> tag have run.
@BeforeGroups: The list of groups that this configuration method will run before. This method is guaranteed to run shortly before the first test method that belongs to any of these groups is invoked.

 TestNG: Test Introduction
 ➤
@AfterGroups: The list of groups that this configuration method will run after. This method is guaranteed to run shortly after the last test method that belongs to any of these groups is invoked.
@BeforeMethod: The annotated method will be run before each test method.
@AfterMethod: The annotated method will be run after each test method.
➤
➤

TestNG: Test Introduction
 ➤
@DataProvider: Marks a method as supplying data for a test method. The @Test method that wants to receive data from this DataProvider needs to use a dataProvider name equals to the name of this annotation.
@ Listeners: Defines listeners on a test class.
@ Parameters: Describes how to pass parameters to a @Test
method.
@ Test: Marks a method as part of the test.
➤
➤ ➤
➤
➤
Testing.xml : TestNG XML file allows user to configure a test suite and execute it from the command line or ant script.
TestNG XML file control the complete execution flow.
TestNG XML file used to define the Parameters for Test Suite/ Case.
TestNG XML file allow Include and Exclude Tests from Execution.
TestNG XML follows specific order of XML Tags.
TestNG: Test Introduction
 ➤ ➤ ➤ ➤
Sample TestNG XML file.
TestNG XML supports multiple Tests.
TestNG XML Supports direct Package Instructions. TestNG XML Supports Specific class execution as well.

➤
➤
➤
Execution Order : TestNG annotations execute in Specific Order. Importance of Execution Order.
What is the Execution Order.  BeforeSuite 
BeforeTest 
BeforeClass 
BeforeMethod  Test  AfterMethod  AfterClass  AfterTest  AfterSuite

➤
➤
Skip Tests : User can skip the execution of Selective Tests while executing the Test Class.
Using enabled = false : If your test case is not ready to use or you want to skip the test then you just need to use enable = false with @Test annotations. 
Syntax – @Test(enabled = false)
Using SkipException() : Add SKipException() statement in your test case what you want to skip and the Test will be skipped at Runtime. 
Syntax– thrownewSkipException(“DeclareReason”);

➤ ➤
➤
TestNG: Test Execution Engine
Prioritise Tests : User can set the Test Priority in TestNG.
Using priority = Number : User can set the Test Case Priority by passing the Priority to @Test Annotation. 
Syntax – @Test(priority = 1)
No Priority means Test is Prioritise to Zero.


➤
➤
Assertion : Assertion is performed to compare the Actual result with expected result.
Assert helps us to verify the conditions of the test and decide whether the test has failed or passed.
Types of Assertion  Hard Assertion   Soft Assertion
 TestNG: Test Execution Engine
 ➤ ➤ ➤ ➤ ➤ ➤ ➤ ➤
Assertions provided by the TestNG.
assertEqual(String actual,String expected) assertEqual(String actual,String expected, String message) assertEquals(boolean actual, boolean expected) assertTrue(condition)
assertTrue(condition, message)
assertFalse(condition)
assertFalse(condition, message)

TestNG: Test Execution Engine
 ➤
➤ ➤
➤
Soft Assertion : In Soft assertion assertAll() should be the last statement of Test Case.
All Assertion will work with Soft Assertion too.
We should instantiate a SoftAssert object within a @Test method. Scope of SoftAssert should only be within the Test method only.
We should never use the same Soft Assertions with multiple test cases.

➤
➤
Test Grouping : Grouping is a feature through which you can easily categorise your test cases based on requirement.
User can assign any Group to TestCase by passing groups name to @Test Annotation. 
@Test(groups={"groupname"}) 
User can maintain the execution of Groups via testng.xml file.
After grouping in Selenium we can specify the include and exclude in testng.xml. 
<include> – It tells testng.xml that which group we need to execute. 
<exclude>- It tells testng.xml which group we have to Skip

➤
➤
➤ ➤
➤
Test Dependency Order : Dependency is a feature in TestNG that allows a test method to depend on a single or a group of test methods.
TestNG allows you to specify dependencies either with:  Using attribute dependsOnMethods in @Testannotations.  Using attribute dependsOnGroups in @Testannotations.
Important Notes on Test Dependency:
The dependency on multiple test methods are configured for a test method by providing the comma separated dependent test method names.
If a dependent method fails, all the subsequent test methods will be skipped, NOT failed.

➤
Test Parameterization : To pass multiple data to the application at runtime, we need to parameterize our test scripts.
This concept which we achieve by parameterization is called Data Driven Testing.
Types of Parameterization in TestNG: 
1. With the help of Parameters annotation and TestNG XML file. 
2. With the help of DataProvider annotation.
➤
➤
TestNG: Test Execution Engine
 ➤
Parametrization via TestNG.xml file : Prefer this way, when you do want to deal with complexity & the number of input combinations are less.
User needs to create an XML file which will store the parameters.
All parameters would be in key-value pair.
In the test, add annotation @Parameters and pass the key to this annotation.

➤
➤
➤
➤ ➤
Data Provider : Data Provider is used to supply Test Data to Test Case.
Data Provider is annotation in TestNG, which attach with a method that returns the data set in the form of two dimensional object array Object[][].
The first array represents a data set whereas the second array contains the parameter values.
Data Provider is key of Data Driven Testing Frameworks.
The DataProvider method can be in the same test class or one of its super classes. It is also possible to provide DataProvider in another class but then the method has to be static.
TestNG: Test Execution Engine
 ➤
User can also provide a name to it using the name attribute of the DataProvider annotation but this is optional. If one hasn’t provided the name, name of the method will be used to refer to it.
Data Provider with ITestContext :
User can use ITestConext to determine what runtime parameters the current test method was invoked with.
With ITestContext user can decide the Test Data for various level/type of Tests.


➤
➤
➤
Listeners : Listeners implements the interface in TestNG and report the real time event when Test Starts, Fails, passes etc.
ITestListener: We can use this listener to analyse test methods, perform logging.
Advantage of Listeners over @BeforeTest, @BeforeMethod,@AfterTest,@AfterMethod etc.