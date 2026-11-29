---
title: "Practical 8: Random Testing and Data Mutation Testing Using JUnit"
published: 2026-11-26
publishedAt: 2026-11-26T11:05:00+08:00
description: "In this week’s practical class, we exercise random testing and data mutation testing using JUnit."
image: "./152549762.jpg"
tags: ["JUnit"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## Introduction

In this week’s practical class, we exercise random testing and data mutation testing using JUnit.

## Task 1: Write Your First JUnit Test Code

1. Write test case code.
    - We now add code to the test() method. Our goal is to test the SumOfArray method. The first step is to generate test data. We will generate an array of 10 elements that each element’s value is 2. The expected result is therefore 20. The following is the pseudo code of the test case.
        1. Declare an array variable called testData of 10 integers to store the test input data;
        2. Declare a variable testResult of integer for store the result;
        3. For each element of the array testData do Assign the value of 2
        4. Call method SumOfArray with testData as the actual parameter and assign the return value to testResult;
        5. Check if testResult equals to 20, i.e. the expected result.
    - Implement the above pseudo code in Java and enter the code to Eclipse. The following is my attempt. Please do not look at it before you finish your own coding

Now run the test code and see if the testing is as you expected. Click the run button. The test result will be displayed on the JUnit panel on the left side of the window. See screen snapshot below.

![](img/Pasted_image_20261124161522.png)

## Task 2: Random Testing and Data Mutation

In this task, we will write a test code to perform random testing on the `SumOfArray` method. To enable checking the correctness of the test result, we will use the idea of data mutation. The idea is as follows.

1. Create an array of random values and assign them to the first test data called `testData1`;
2. Generate a second test data called `testData2` by multiple each elements of `testData1` by 3;
3. Test the `SumOfArray` on the first test data `testData1` and record the result to variable `testResult1`;
4. Test the `SumOfArray` method again on the second test data `testData2` and record the result to variable `testResult2`.
5. The `testResult2` should be 3 times of `testResult1`. Check if this is correct as the test oracle.

Moreover, we will also try to use two other methods in the Junit test framework, i.e. the `@before` and `@after` methods.

- Create a new JUnit Test Case with the name `ArithmaticsTest1`. (*Please follow the same process as in task 1.*)
- Declare the variables as the properties of the test class (rather than local variables of the `test()` method.)
- Put the code that generate test data (including `testData1` and `testData2` in the `@before` method. This method will be executed before the `test()` method execution.
- Put the method calls to `SumOfArray` method in the `test()` method.
- Put the checking correctness code in the `@test` method after the calls to `SumOfArray`.
- Put the release statement of local variable in the `@after` method. This method will be executed after the `test()` method.
 
Note that, here our use of `@before` and `@after` methods are used to create and dispose objects and other resources. This is the typical uses of these methods.

## Task 3: Run a Set of Test Cases in JUnit

A set of test cases can be run in JUnit. In order to share and reuse test resources between test cases, such test code can be put in the `@BeforeClass` and `@AfterClass` methods. These two methods only execute once before/after the set of test cases are executed.
In this task, we refactor the existing test cases and generate a few more test cases to exercise this function.
- Refactoring test case `ArithmaticsTest1` by creating a super class called `ArithmeticsTests` and let `ArithmeticTest1` extends it, moving the code that generate an array of 10 random numbers to the method `@BeforeClass`. The variable declarations for `testData1` and `testResult1` should also be moved to the superclass and declared as static. The following is the code of the super-class.

```java
public class ArithmeticsTests {
    // This is the superclass of all test cases
    
    // declare variables for test data and results
    static int[] testData1 = new int[10];
    static int testResult1;
    
    int[] testData2 = new int[10];
    int testResult2;
    
    @BeforeClass
    public static void setUpBeforeClass() throws Exception {
        //generate random input data as seed
        Random randomGenerator = new Random();
        Arithmetics A = new Arithmetics();
        for (int i = 0; i < 10; i++)
            testData1[i] = randomGenerator.nextInt();
        // call the method
        testResult1 = A.SumOfArray(testData1);
    }
}
```

- Generate test cases that are slightly different in the data mutation, for example, by multiplying each element of the random values by 2, 5, etc. The following is one of such a test case class.

```java
public class ArithmeticsTest5 extends ArithmeticsTests {
    
    private Arithmetics A;
    
    @Before
    public void setup() throws Exception {
        A = new Arithmetics();
        // generate another test input from the existing one by tines 3 to each element
        for (int i = 0; i < testData1.length; i++) {
            testData2[i] = testData1[i] * 5;
        }
    }
    
    @After
    public void tearDown() throws Exception {
        A = null;
    }
    
    @Test
    public void test() {
        
        // cart the method again.
        testResult2 = A.SumOfArray(testData2);
        
        // check the results is correct or not
        assertTrue(testResult1 * 5 == testResult2);
    }
}
```

- Run all test cases of the testing project. Select all the files in the directory on the top right panel, names `ArithmeticsTest0`, `ArithmeticsTest2`, …, `ArithmeticsTest5`, right click and select run ‘Arithmetics0 and…’, as shown in the snapshot below.

![](img/Pasted_image_20261124165310.png)

- All the test cases of the project will be executed one after another. The following is the screen snapshot of the execution result.

![](img/Pasted_image_20261124165343.png)

Source: [pract8-chc6072.docx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fpract8-chc6072_3.docx&wdOrigin=BROWSELINK)
