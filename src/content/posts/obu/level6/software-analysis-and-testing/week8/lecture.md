---
title: "Lecture 8: Software Test Automation"
published: 2026-11-24
publishedAt: 2026-11-24T14:30:00+08:00
description: "The theory of software test automation, Technical skills for the uses of testing tools."
image: "./152553230.png"
tags: ["Automated Testing"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## This Week’s Learning Outcomes

- The theory of software test automation:
    - Various types of testing tools
    - Architectural of xUnit test automation frameworks
    - Architecture of GUI test automation tools
- Technical skills for the uses of testing tools
    - Uses of JUnit for testing Java units

## Software Test Automation

- Software test automation refers to the development and employment of automated software testing tools and software artifacts to perform software testing 
- Goals:
    - Reduce test cost
    - Improve test speed
    - Ensure software quality
        - Reducing the human errors during testing
        - Improving test quality, such as adequacy and coverage
        - Enabling integration with other development and quality assurance activities, e.g. reproducible errors for debugging 
    - Increase the value of software assets 
        - E.g. test scripts associated to components become valuable asset that can be sold to the customers. 
    - Enable effective and efficient management

## Current State of Art

| Best Practice                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Limitations                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| - GUI-based record-and-reply testing tools<br>    - A number of tools available on the market<br>    - Widely used in the industry<br>- xUnit test automation framework<br>    - Widely used in the industry where agile methodology is employed<br>    - Writing test scripts/code has become programmers’ task<br>- Combinatorial testing tools <br>    - Becoming accepted by the industry<br>- Test coverage measurement tools<br>    - Partially used in the safety critical software industry sector | - Recorded test scripts often have to be edited to be useful<br>- Writing and editing test scripts/code are time consuming, error-prone and technically challenging<br>- Reusability of recorded test scripts are poor. It is difficult to reuse test scripts when software changes its GUI<br>- Being cost effective only if test scripts are run more than 3 times<br>- Solutions to hard problems of software test automation, such as generation of test cases, test oracle, are not mature, yet. |

## Test Automation and Development Methodology

- Support testing in the context of various software development process models
    - Heavy weight processes. For example: 
        - Test case generation for white-box testing 
    - Evolutionary processes. For example: 
        - Regression test prioritization
    - Agile processes. For example:
        - xUnit test automation frameworks
- Support testing in different development paradigms
    - Object Oriented SD. For example: 
        - xUnit test automation framework
        - MuJava

## Testing Activities to be Automated

- Test case generation 
- Test oracle and test result checking 
- Test driver, stubs, harness and test script generation 
- Test adequacy and coverage measurement 
- Test effective analysis, and  test report generation
- Test related software artifact generation, e.g. test plan generation
- Maintenance, reuses, management of testing activities and recourses

## Supported Testing Methods and Techniques

- Structural testing 
- Functional testing 
- Fault-based testing
- Partition testing and combinatorial testing
- Random testing
- Performance testing, load testing and stress testing
- Metamorphic Testing 
- Usability testing
- Risk-based testing, etc.

## XUnit

A family of testing tools:

- SUnit, the first of this kind for TDD in SmallTalk, designed by Kent Beck in 1998
- JUnit for supporting test driven development in Java
- CppUnit for C++
- PyUnit for Pyrhon
- PHPUnit for PHP
- many others exist

> A list of XUnit tools on wikipedia:  
> https://en.wikipedia.org/wiki/List_of_unit_testing_frameworks 

## Features of xUnit Tools

- Specifying a test as a <span style="color: red"><b><i>test method</b></i></span>
- Specifying the expected test result for each test in the form of calls to <span style="color: red"><b><i>assertion methods</b></i></span>
- Encapsulating test method and expected test results in a <span style="color: red"><b><i>test unit</b></i></span> and associate it to the software unit under test
- Aggregating a collection of tests into <span style="color: red"><b><i>test suites</b></i></span> that can be run as a single operation by calling the test methods
- Setting up and tearing down objects that are needed for executing tests, which are called <span style="color: red"><b><i>test fixtures</b></i></span>
- Executing a test or a test suite through a <span style="color: red"><b><i>test runner</b></i></span>
- Collecting and reporting the <span style="color: red"><b><i>test results</b></i></span> when the code of the program is tested

## Execution of a Test Suite

![](img/Pasted_image_20261124153842.png)

## JUnit 4.x Implementation

- JUnit is implemented using the <span style="color: orange">metadata</span> (<span style="color: orange">annotation</span>) feature of Java SE 5
- Metadata allows programmer to add <span style="color: orange">annotations</span> to the code for
    - Generate documentation
    - Compiler processing (for example, @Deprecated)
    - Code generation
    - Runtime processing, etc. 

> <span style="color: #000090"><i>See the follow online tutorial of Java annotation if you are not familiar with the Java Annotation facility:</i></span>  
> https://docs.oracle.com/javase/tutorial/java/annotations/index.html 

## JUnit 4.x Defined Annotations

`@Test`

- It annotates a method to indicate it as a test method.
- It may have two types of parameters:
- *expected*: expect to throw a named exception
- *timeout*: set timeout (in milliseconds)


| Annotation                          | Description                                             |
| ----------------------------------- | ------------------------------------------------------- |
| `@Test`<br>`public void method()`   | It identifies a method as a test method.                |
| `@Test(expected = Exception.class)` | Fails if the method does not throw the named exception. |
| `@Test(timeout=100)`                | Fails if the method takes longer than 100 milliseconds. |

---

`@Before` and `@After`

- It annotates a method
- It indicates a method is setup (or teardown) method


| Annotation                          | Description                                                                                                                                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@Before`<br>`public void method()` | The method is executed before each test.<br>It is used to prepare the test environment (e.g., read input data, initialize the class).                                                                         |
| `@After`<br>`public void method()`  | The method is executed after each test.<br>It is used to cleanup the test environment (e.g., delete temporary data, restore defaults).<br>It can also save memory by cleaning up expensive memory structures. |

---

```java
public class ArithmeticsTest {

    @Before
    public void setUp() throws Exception {
    }

    @After
    public void tearDown() throws Exception {
    }

    @Test
    public void powerOftwo() {
    }

    @Test
    public void timesOfThree() {
    }

    @Test
    public void sumOfArray() {
    }
}
```

---

`@Ignore`

- It annotates a method
- It indicates a test method is ignored when run the test

| Annotation                          | Description                                                                                                                                                                                                                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@Ignore`<br>`public void method()` | It annotates a test method. It indicates that the test method not to be run<br>This is used when, for example:<br>(a)the underlying code has been changed but the test case has not yet been adapted.<br>(b)if the execution time of this test is too long to be included, etc. |

## JUnit 4.x Assert Statements

`fail(String)`: The method fails. The String parameter is optional.  
`assertTrue([message], boolean condition)`: The condition is true.  
`assertFalse([message], boolean condition)`: The condition is false.  
`assertEquals([String message], expected, actual)`: Two values are same.  
`assertEquals([String message], expected, actual, tolerance)`: The float or double values match. The tolerance is the number of decimals which must be the same.  
`assertNotEquals([String message], expected, actual)`: Two values are not same.  
`assertNull([message], object)`: The object is null.  
`assertNotNull([message], object)`: The object is not null.  
`assertSame([String], expected, actual)`: The variables refer to the same object.  
`assertNotSame([String], expected, actual)`: The variables refer to different objects.  

## Weakness of xUnit

- Manual coding of test classes [+manual]
    - write test code to represent test cases in test methods 
    - translate specification into assertion methods
- Lack of support to the measurement of test adequacy
    - There is no facility in the existing TAFs that enables the measurement of test adequacy.
- Lack of support to testing interactive systems driven by GUI
- Lack of support to testing behaviour intensive systems

[+manual]: labour intensive, and error prone.

## GUI-based Regression Testing Tools

- Key features:
    - Support regression testing of applications by recording-replaying test scripts
    - Integrate into project lifecycle management
    - Integrate with agile development process
- Examples:
    - **WinRunner** (for Windows applications)
        - Mercury Interactive WinRunner →
        - HP WinRunner as a functional test suite, worked with [HP QuickTest Professional](https://en.wikipedia.org/wiki/HP_QuickTest_Professional) <span style="color: #000090">→</span>
        - HP Application Lifecycle Management
    - **Selenium** (for web applications)
        - Originally developed by Jason Huggins in 2004 as an internal tool at ThoughtWorks
        - Selenium 2: started in 2009
        - Selenium 3.0: 13 Oct. 2016

> <span style="color: red">Huggin’s Joke: “<i>You can cure mercury poisoning by taking selenium supplements.</i>”</span>

## Summary

- Overview of software test automation
    - Type of test automation tools
    - Roles in software development and evolution
- Architectures of automated testing tools
    - JUnit: xUnit test automation framework
        - JUnit 3.x: class extension-based implementation approach
        - JUnit 4.x: annotation-based implementation approach
    - Selenium: GUI-based testing tool for Web Apps
        - Selenium 1.0 architecture
        - Selenium 2.0 architecture

<video controls>
  <source src="https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/java-unit-testing-junit-tutorial-how-create-and-use-unit-tests_0.mp4" type="video/mp4" />
  <p>
    你的浏览器不支持 HTML5 视频。这里有一个<a
      href="https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/java-unit-testing-junit-tutorial-how-create-and-use-unit-tests_0.mp4"
      download="java-unit-testing-junit-tutorial-how-create-and-use-unit-tests_0.mp4"
      >视频</a
    >链接。
  </p>
</video>

<video controls>
  <source src="https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/what-automated-testing.mp4" type="video/mp4" />
  <p>
    你的浏览器不支持 HTML5 视频。这里有一个<a
      href="https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/what-automated-testing.mp4"
      download="what-automated-testing.mp4"
      >视频</a
    >链接。
  </p>
</video>

Source: [chc6072-lecture8.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fchc6072-lecture8_4.pptx&wdOrigin=BROWSELINK)
