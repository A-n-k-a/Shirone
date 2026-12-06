---
title: "Week 9 Exercise: Software Validation, Verification and Testing"
published: 2026-12-01
publishedAt: 2026-12-01T09:45:00+08:00
description: "This exercise is designed to enhance your understanding the principles of software validation, verification and testing (VV&T) and developing your skills of applying VV&T techniques and methods."
image: "./141634006.jpg"
tags: ["Practical", "Software Validation", "Software Verification"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

This exercise is designed to enhance your understanding the principles of software validation, verification and testing (VV&T) and developing your skills of applying VV&T techniques and methods.

## Part 1. Static VV&T Techniques

In the practical class, work with a group of 4~5 students to exercise the walk-through techniques to validate and verify a sequence diagram in UML.

### 1. The context of the application

Agate is an advertising agency that provides services to its clients to perform advertising campaigns. Each campaign includes one or more adverts of various types. When a campaign starts, the manager responsible estimates the likely cost of the campaign and agrees it with the client. When the campaign is completed, the actual cost is recorded.

### 2. The software model in a UML sequence diagram

Below is the sequence diagram for a scenario in the _check campaign budget_ use case.

![](img/Pasted_image_20261130124304.png)

<center>Figure 1. Sequence Diagram for a scenario in Check Campaign Budget use case</center>

### 3. The Walk-through method for sequence diagrams:

A walk-through of UML sequence diagram can be performed as follows:

- Follow the sequence of messages passed between the objects and record the information about (a) the sender, (b) the receiver, (c) the contents of the messages.
- Examine the recorded information and try to identify possible problems such as missing information or possible exceptional situations that may happen.

*Please use the form provided in the file* “Practical9AnswerSheet1.doc” *to record the process of walkthrough.*

## Part 2. Dynamic Testing

Consider the following two Java programs.

**(a) Calculation of the power of two of an integer value**

```java
/*************************************************************************
 *  Compilation:  javac PowersOfTwo.java
 *  Execution:    java PowersOfTwo N
 *  
 *  This program takes a command-line argument N and prints a table of
 *  the powers of 2 that are less than or equal to 2^N.
 *
 *  % java PowersOfTwo 5
 *  0 1
 *  1 2
 *  2 4
 *  3 8
 *  4 16
 *  5 32
 *
 *  % java PowersOfTwo 6
 *  0 1
 *  1 2
 *  2 4
 *  3 8
 *  4 16
 *  5 32
 *  6 64
 *
 *  Remarks
 *  ------------
 *  Only works if 0 <= N < 31 since 2^31 overflows an int.
 *
 *************************************************************************/

public class PowersOfTwo {
    public static void main(String[] args) {
        
        // read in one command-line argument
        int N = Integer.parseInt(args[0]);
        
        int i = 0;                // count from 0 to N-1
        int powerOfTwo = 1;       // the ith power of two
        
        // repeat until i equals N
        while (i <= N) {
            System.out.println(i + " " + powerOfTwo);   // print out the power of two
            powerOfTwo = 2 * powerOfTwo;                // double to get the next one
            i = i + 1;
        }
    }
}
```

**(b) Calculation of the average of a sequence of real numbers**

```java
public class Average { 
    public static void main(String[] args) { 
        int count = 0;       // number input values
        double sum = 0.0;    // sum of input values
        // read data and compute statistics
        while (!StdIn.isEmpty()) {
            double value = StdIn.readDouble();
            sum += value;
            count++;
        }
        // compute the average
        double average = sum / count;
        // print results
        StdOut.println("Average is " + average);
    }
}
```

### 1. Structural Testing

*a) Branch Coverage*

1. Draw a flow graph for the program.
2. Find a set of paths of the flow graph that is adequate according to the branch coverage.
3. For each of the path in your answer to the above question, find a test data that executes the path.

*b) Cyclomatic Adequacy*

1. Calculate the cyclomatic complexity of the program. 
2. Find a set of paths of the flow graph that is adequate according to the cyclomatic adequacy criterion. 
3. For each of the path in your answer to the above question, find a test data that executes it.

### 2. Fault-based testing

*a) Error-seeding:*

1. Insert some faults into the program in order to apply error-seeding testing.
2. Use the test cases of your answer for structural testing with branch coverage to test the program and calculate the fault-detecting rate.
3. Use the test cases of your answer for structural testing with cyclomatic adequacy criterion to test the program and calculate the fault-detection rate.

*b) Mutation Testing:*

1. Apply the following mutation operators to the program to generate mutants.
    1. Replace a constant with a constant that is slightly greater than the constant;
    2. Replace a constant with a constant that is slightly less than the constant; 
    3. Replace an occurrence of “+” with “-” in integer expressions;
    4. Replace an occurrence of “+” with “\*” in integer expressions.
2. Use the test cases of your answer for structural testing with branch coverage to test the program and calculate the mutation score.
3. Use the test cases of your answer for structural testing with cyclomatic adequacy criterion to test the program and calculate the mutation score.

## Part 3. Case Study

For the Mobile Online Restaurant Booking system, do the following test planning activity.

### 1. Test Plan for Functional Testing

(a) Use the use case diagram that you have developed in the previous weeks on this case study to analyse the potential risks associated to each use case, and then make a risk-based testing plan by giving different priorities to test each use case of the system. **_Note_**: _The risk associated to a use case can be estimated by estimating the cost of potential errors in the design, implementation and operation of the system in the use case and the expected frequency of usage of the use case._  
(b) For each identified user type of the system, select one use case of the user type, using the activity diagram of the use case to develop a test plan in the form of a set test cases for testing the use case. The test plan should cover all possible paths in the use case. **_Note_**: _Ideally, the selected use case should be of highest priority according to the result of_ Question 1.(a).  
(c) For each test case in your answer to Question 1.(b) above, to generate a set of test data to cover all possible potential errors identified in the risk analysis of the use case in Activity 1.a above. **_Note_**: _There should be at least one test data for each test case_.  

### 2. Test Plan for Model Driven Structural Testing

a) Use the sequence diagram for a use case to develop a set of test cases for the use case that covers all possible linear sequences of messages that are valid according to the sequence diagram. ***Note:** You may reuse your answer to* Question 1.(b) *above. But, you will often need to add more test cases*.  
b) For each test case produced in your answer to Question 2.(a), generate a test data that will cause the test case executed (i.e. the test data will cause the linear sequence of messages passed between the objects). **_Note_**_: You may reuse the test cases generated in your answer to_ Question 1.(c) _above. But, often, you will need to add more test data_.  
c) For each class in the class diagram, from the test data generated in your answer to questions 1.(c) and 2.(b) find the test data to test the class as the unit test data for the class. Check whether the unit test data set for the class covers all methods all attributes. If not, add unit test data to test the class.  

Source:
<a href="/obu/level6/software-engineering/week9/CHC6173-2022-Practical%209%20-%20Validation%20Verification%20and%20Testing.docx" class="office-preview">
  CHC6173-2022-Practical 9 - Validation Verification and Testing.docx
</a>

<script>
document.querySelectorAll("a.office-preview").forEach((link) => {
  const fileUrl = new URL(
    link.getAttribute("href"),
    window.location.href
  ).href;

  const previewUrl = new URL(
    "https://view.officeapps.live.com/op/view.aspx"
  );

  previewUrl.searchParams.set("src", fileUrl);

  link.href = previewUrl.href;
  link.target = "_blank";
  link.rel = "noopener noreferrer";
});
</script>

[CHC6173-Practical 9 - Walk Through Answer Sheet1.pdf](/obu/level6/software-engineering/week9/CHC6173-Practical%209%20-%20Walk%20Through%20Answer%20Sheet1.pdf)

[CHC6173-Practical 9 - Walk Through Answer Sheet2.pdf](/obu/level6/software-engineering/week9/CHC6173-Practical%209%20-%20Walk%20Through%20Answer%20Sheet2.pdf)
