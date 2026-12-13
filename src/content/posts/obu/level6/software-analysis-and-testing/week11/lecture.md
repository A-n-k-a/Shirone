---
title: "Lecture 11: Software Metrics and Measurement"
published: 2026-12-08
publishedAt: 2026-12-08T15:20:00+08:00
description: "Understanding the theoretical foundation of measurement in general; Technical knowledge and skill of software metrics."
image: "./152792737.png"
tags: ["Software Metrics", "Measurement"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## This Week’s Learning Outcomes

- Understanding the theoretical foundation of measurement in general
    - The representation theory of measurement (a mathematical theory of measurement)
    - Meaningful uses and processes of measurement data 
- Technical knowledge and skill of software metrics
    - Measurement of software quality (e.g. defect-based measures)
    - Measurement of software size (e.g. length and complexity)

## What is measurement?

***Measurement*** is the process by which <span style="color: red">numbers</span> or <span style="color: red">symbols</span> are assigned to <span style="color: red">attributes</span> of <span style="color: red">entities</span> in the real world in such a way as to describe them according to clearly defined rules. 
- Entity: 
    - **Object**, such as a person, a room, a piece of program code
    - **Event**, such as a journey, a testing
- Attribute: 
    - A **feature** or **property** of an entity, e.g. the height of a person, the area of a room, the length of a program, the distance of a journey, the adequacy of a test
- Descriptor: 
    - **Number**: 
        - 25 ㎡, 180 cm, 10K lines, 15 miles, 100%, -10°C
    - **Symbol**: 
        - *Fuel quality*: regular, premium, super;
        - *Clothing size*: small, medium, large;

## Measurement in Software Engineering

- Managers:
    - *What does the development process cost*? <span style="color: blue">Measuring time and effort of a development process</span>
    - *How productive is the staff*? <span style="color: blue">Measuring the size and complexity of the product and the time spent on produce it</span>
    - *How good is the code being developed*? <span style="color: blue">Measuring the quality of the software, such as reliability, usability, efficiency, etc.</span>
    - *Will the user be satisfied with the product*? <span style="color: blue">Measuring the correct implementation of functionality, as well as other quality attributes</span>
- Engineers:
    - *Are the requirements testable*? <span style="color: blue">Specifying requirements in a measurable, objective and testable way.</span>
    - *Have we found all the faults*? <span style="color: blue">Measuring the fault detection rate</span>
    - *Have we met our product or process goals*? <span style="color: blue">Measuring on various characteristic features of the product and process</span>
    - *What will happen in the future*? <span style="color: blue">Measuring for the prediction of future changes and modifiability</span>

## Roles of Measurement in SE

- Understanding
    - Measuring various attributes of software development process and artifacts helps us to understand what is happening during the development and maintenance
- Control
    - Measurement allows us to control what is happening on a project through understanding the current state and predicting what is like to happen, and then make changes to process and/or product
- Improvement
    - Measurement encourage improvement of process and product through:
        - objectively measuring achievement and identifying problems 
        - optimization of planning and resource allocation

> <span style="color: blue"><b>DeMarco’s Rule</b>: You can neither control nor predict what you cannot measure.</span>

## Theoretical Foundation of Measurement

<center><h3>Representational Theory of Measurement</h3></center>

**Definition.** A measurement consists of three elements:

1. An empirical relation system ***Q*** = (*Q*, *R*), where
    - *Q* is a set of entities under measurement;
    - *R* = {*R*<sub>1</sub>, *R*<sub>2</sub>, …, *R*<sub>n</sub>} are relations on *Q*;
2. A numerical relation system ***N*** = (*N*, *P*), where
    - *N* is a set of numerical values or symbols,
    - *P*={*P*<sub>1</sub>, *P*<sub>2</sub>, …, *P*<sub>n</sub>} are relations on *N*;
3. A mapping *M*: *Q* → *N* such that for all x<sub>1</sub>, …, x<sub>k</sub> in Q,<br>R<sub>i</sub>(*x*<sub>1</sub>,…, *x*<sub>k</sub>)  <==> *P*<sub>i</sub> (*M*(*x*<sub>1</sub>), …, *M*(*x*<sub>k</sub>)),<br>for *i* =1, 2, …, n. 

![](img/Pasted_image_20261208155302.png)

## Example: Heights of Persons

- Empirical Relation
    - Q (Entities): human bodies;
    - R (relations):
    - R1(x<sub>1</sub>, x<sub>2</sub>): x<sub>1</sub> is taller than x<sub>2</sub>, <span style="color: blue">e.g. Hong is taller than John</span>
    - R<sub>2</sub>(x<sub>1</sub>, x<sub>2</sub>, x<sub>3</sub>): if x<sub>1</sub> stands on the head of x<sub>2</sub> is of the same height of x<sub>3</sub>.
- Numerical Relation: 
    - N (numerical values): positive real numbers (cm);
    - P (relation on numbers):
        - P<sub>1</sub>(v<sub>1</sub>, v<sub>2</sub>):  v<sub>1</sub> > v<sub>2</sub>
        - P<sub>2</sub>(v<sub>1</sub>, v<sub>2</sub>, v<sub>3</sub>): v<sub>1</sub> + v<sub>2</sub>, = v<sub>3</sub>

![](img/Pasted_image_20261208155752.png)

## Valid Measurement

- Given an empirical world ***Q*** = (*Q*, *R*)
    - A mapping *M* from Q to a formal numerical relation world ***N*** = (*N*, *P*) that satisfies the representation condition is a <span style="color: red"><b>valid</b></span> measurement.
- Uniqueness of measurement?
    - There may be many different formal numerical system ***N*** = (*N*, *P*) and valid mappings *M* from ***Q*** to ***N***.
    - For example, measuring human body’s height in centimeters, inches, etc.

![](img/Pasted_image_20261208160046.png)

## Admissible Transformations

- Definition: 
    - Let ***Q*** = (*Q*, *R*) be a given empirical relation system
    - ***N*** = (*N*, *P*) and ***N’*** = (*N’*, *P’*) be two formal numerical relation systems with mappings M and M’ be valid measurements of Q, respectively. 
    - We say that a function f : N → N’  is an admissible transformation [+transformation], if  for all x in Q, we have that 

$$
M'(x) = \phi(M(x))
$$

- Example: 
    - Height in Centimeter = 2.54 × Height in Inch<br>$\textcolor{blue}{\phi(x)} = 2.54 × \textcolor{blue}{x}$

[+transformation]: Conversion from one measure to another

![](img/Pasted_image_20261208171356.png)

## Meaningfulness in Measurement

- Statement involving measurement
    - John is twice as tall as Smith
    - The age of the President of the United States is 71
    - Today’s temperature is twice of the temperature of yesterday
    - The cost (in terms of money) of fixing a bug in a program code is twice as the cost of fixing a fault in requirements specification
    - The size of the program is 100 LOC
- **Definition**: A statement involving measurement is meaningful if its truth value is <span style="color: red"><b>invariant</b></span> of admissible transformations. 
- For example: 
    - Height(John) = 2 Height(Smith) 
    - Height’(x) = $\alpha$ Height(x)
        - ==> Height’(John) = 2 Height’(Smith)

![](img/Pasted_image_20261208171643.png)

## Indirect Measurement

- An entity on a complex attribute can be measured by measuring a number of sub-attributes and calculating the result from them using a well defined formula
- Example:
    - Density *d* of physical objects: *d = m/V*
        - where *m* is the mass and V is the volume.
    - Test efficiency *TE = D/E*,<br>where *D* is the number of defects discovered in testing, *E* is the effort measured in person months.

## Classification of Software Measurements

可能会考

- **Types of entities**
    - *Process*:
        - Measuring the attributes of the development process
        - E.g. the cost, risk, effort, time, completion ratio
    - *Product*:
        - Measuring the attributes of the produced artifacts
        - E.g. the quality and size of program code, models, specification, test cases, etc.
    - *Resource*:
        - Measuring attributes of the entities required by the development activities
        - E.g. the productivity of developer and team, the effectiveness of method, and tools, etc.
- **Types of attributes**
    - *Internal*: measured purely in terms of the entity itself
    - *External*: measured with respect to how entity relates to its environment
- **Purposes of measurement**
    - To understand the current state
    - To predict the future situation

## Measurement of SW Complexity

Aspects of SW Complexity

- Problem complexity:
    - Computational complexity, measures the complexity of the underlying problem, for example, NP complete problem
- Algorithmic complexity:
    - Complexity of the algorithm implemented to solve the problem
- Structural complexity:
    - Complexity of the structure of the software that implements the algorithms
    - For example: control flow structure, hierarchical structure, modular structure, etc.
- Cognitive complexity:
    - The effort required to understand the software, also known as comprehensibility

## SW Structural Complexity

- Control flow structure
    - Model: flow graph
    - Measurements: 
        - Number of nodes
        - Number of edges
        - Structuredness:
            - 0, if it cannot be represented as composed by structured statements
            - 1, if it is composed by structured statements
        - McCabe’s cyclomatic complexity measure: the number of linear independent paths in the flow graph

## Measuring SW Quality

- Defect-based quality measures
- Defect-density:

$$
\text{Defect density} = \frac{\text{number of known defects}}{\text{product size}}
$$

- Spoilage:

$$
\text{System spoilage} = \frac{\text{Time to fix post-release defects}}{\text{Total system development time}}
$$

![](img/Pasted_image_20261208172600.png)

### Example: Defect Density Data <br>(Grady 1987)

![](img/Pasted_image_20261208172829.png)

### Example: Hitachi Data

![](img/Pasted_image_20261208172858.png)

The figure show quality improvement at Hitachi in 3 years.

## Other Defect-based Measures

AT&T Bell Laboratory Measures

- Cumulative fault density for faults found internally
- Cumulative fault density for faults found externally by customers
- Total number of serious faults found
- Mean time to close serious faults
- Number of errors found by high-level design review per KNCSL
- Number of errors found by low-level design review per KNCSL
- Number of errors found by code inspection per inspected KNCSL
- Number of errors found by testing and integration per KNCSL
- Number of faults found in system test per developed KNCSL
- Number of faults found in first application site test per developed KNCSL
- Number of found problems per developed KNCSL

## Test Adequacy Measurement

- **Definition**: 
    - A test adequacy measurement is a mapping *M* from testing *T* to real numbers r in the unit interval \[0,1\] such that the greater is *M*(*T*), the more adequate is the test *T*. 
- **Examples**: 
    - *Statement coverage*: percentage of statements (or more formally the nodes in the flow graph) executed during testing;
    - *Branch coverage*: percentage of branches (or more formally, the edges in the flow graph) executed during testing;
    - *Mutation score*: the percentage of non-equivalent mutants killed by testing
- **Relation to test adequacy criteria**
    - In general, every test adequacy criteria can be expressed as a test adequacy measurement. 

## Summary

- Representation Theory of Measurement
    - The mathematical structure of measurement:
        - empirical relation system
        - formal relational system
        - Mapping from the empirical system to formal system
    - A measure is the number or symbol assigned to an entity by the mapping in order to characterize an attribute. 
    - The basic notions of measurement theory
- Practices of measurement in software engineering
    - Types of measurements

Source: [chc6072-lecture11.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fchc6072-lecture11_3.pptx&wdOrigin=BROWSELINK)
