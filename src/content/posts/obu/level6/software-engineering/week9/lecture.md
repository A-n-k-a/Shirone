---
title: "Verification, Validation & Test"
published: 2026-11-30
publishedAt: 2026-11-30T08:10:00+08:00
description: "Understanding the principles of software validation, verification and testing methods and techniques."
image: "./106038814.png"
tags: ["Software Validation", "Software Verification"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

## Learning Outcomes

- Understanding the principles of software validation, verification and testing methods and techniques
    - Basic concepts, processes, methods, techniques, tools
- Developing practical skill of
    - Static validation and verification techniques and methods
        - Formal review, Fagan Inspection, <span style="color: #7A909E">Paraphrasing, Prototyping, Animation</span>
    - Dynamic test techniques and methods
        - Functional test, structural testing, fault based testing <span style="color: #7F7F7F">and error based testing</span>

## Validation vs Verification

| Validation                                                                                                                                                                                                                                                                                                             | Verification                                                                                                                                                                                                                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *Whether the developed system is what the user wanted.*                                                                                                                                                                                                                                                                | *Whether the developed system is what have been specified*                                                                                                                                                                                                                                                                       |
| - To prove that a system satisfies users’ requirements<br>- Users’ requirements may or may not be elicited <br>- Users’ requirements may or may not be documented accurately and completely<br>- Whether or not users’ requirements are satisfied cannot be formally proved<br>- Users’ requirements change frequently | - To prove that a program is consistent with respect to the specification. <br>- A program formally proved to be consistent w.r.t. a specification can still fail to satisfy users’ requirements<br>- Consistency between software artefacts can be formally defined and proved<br>- Program can be derived from a specification |

## Dynamic Test vs Static Analysis

- Dynamic testing<br>Verifying and validating software quality (e.g. correctness) <span style="color: #C90044">through executing</span> software on a sample of input space
- Static analysis<br>Assessing and examining software quality through analysing software documents, code as well as other software artifacts <span style="color: #C90044">without executing</span> the program

| Analysis Techniques                                                                                                                                                                         | Testing Techniques                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| - Formal review<br>- Fagan Inspection<br>- Symbolic execution <br>- Formal proof of correctness<br>- Model checking <br>- Metrics and measurement<br>- Simulation and prototyping<br>- etc. | - Functional testing<br>- Structural testing<br>- Fault-based testing<br>- Error-based testing<br>- Data-based testing<br>- etc. |

## 1. Static VV&T Techniques and Methods

- Review
    - Read and comments on the documents 
    - Typical technique: *Walk-through*
- Inspection
    - Assess documents according to a set of criteria
    - Typical technique: *Checklist*
- Prototyping 
    - Develop a prototype system 
    - Typical technique:<br>*GUI prototype*
- Animation
    - Animate the execution of the systems as represented in formal models
    - Typical technique: Symbolic execution of formal specifications
- Paraphrase graphic and/or formal models
    - Translate graphic and/or formal models into natural language to enable review and inspection by non-expert stakeholders
    - Typical technique: Activity list

> *Applicable artefacts:*  
> - Requirements definitions  
> - Software models  
> - Formal specifications  
> - Designs  
> - Source code, etc.  

### Formal Reviews

- Purposes: 
    - To analyse documents’ consistency, satisfaction of requirements, and suitability for implementation, etc. 
- Types: 
    - Customer/user reviews
        - involving the customer and/or users of the system 
        - Aimed at confirming the requirements are what the customer and/or users expected
    - Expert reviews
        - Performed by domain experts 
        - Aimed at detecting domain specific problems or concerns
    - Technical peer reviews 
        - An internal review performed by the technical team 
        - Aimed at detecting technical problems

### Peer Reviews

- Step-by-step technique
    - Draw diagrams
    - Explain
    - Notice how you feel
- Related to other techniques
    - Buddy checking
    - Cardboard programmer
    - Backing your hunches
    - Pair programming
- Non-goals
    - Project tracking
    - Phase-exit checkpoint
    - Education
    - Personal assessment

> See also  
> - https://satc.gsfc.nasa.gov/Documents/fi/gdb/fitext.txt  
> - “Code Complete” by Steve McConnell (Ch 24)

### Formal Peer Review

Participants, Roles, and Techniques

- **Participants: (3 to 6 persons)**
    - **Author**
    - **Moderator**
    - **Recorder**
    - **2 Inspectors**
- **Review Material:** 
    - **Software artefacts under review**
    - **Supporting documents**
- **Venue: A private room**
- **Typical techniques: Walk through**

### Walk Through

- An effective static analysis technique for formal review 
- Suitable for requirements models, designs and source code, etc. 
- The basic idea
    - Test data are selected and the software is simulated manually. 
    - The test data are "walked through" the system, with intermediate results kept on a blackboard or a sheet of paper
- The key issues:
    - Keep the test data simple
    - Encourage discussion, not just to complete the simulation 
    - Most errors are discovered by questioning the developer's decisions, rather than by examining the test data

#### Example: Walk-through a Model

- Behaviour state machine for the Patient class

![](img/Pasted_image_20261130082407.png)

### Test Case: An Unhealthy Patient Admitted

| State             | Event           | Condition            | Action            | New state         | Questions to ask                                                                                                                    |
| ----------------- | --------------- | -------------------- | ----------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Start             | Enters Hospital | null                 | null              | Waiting           |                                                                                                                                     |
| Waiting           | Checks in       | null                 | null              | Admitted          | Is there any condition for the patient to be admitted?<br>What does the patient need to do to be admitted?                          |
| Admitted          | null            | Diagnosis =Unhealthy | Medical Treatment | Under observation | How could diagnosis be known?<br>What event trigs the transition to happen?                                                         |
| Under observation | null            | Diagnosis =Healthy   | null              | Released          | What do the patient and the system need to do to become released?                                                                   |
| Released          | Time > 2 weeks  | null                 | null              | *Finish*          | What does it mean when it reaches the finish state?<br>Is the time of 2 weeks long enough or too long for the record to be deleted? |

### Fagan Inspection

- Participants: 
    - A team of testers including the software developer. 
- Process:
    - A step-by-step reading of the software engineering product, with each step checked against a predetermined list of criteria, called *check list*. 
    - The developer narrates the reading of the product and finds many errors just by the simple review act of reading aloud. 
- Results: 
    - Errors are determined as a result of discussion with team members and by applying the checklist

### Checklist

- A list of questions which the analyst uses to assess the software artefacts
    - General rather than restrictive, not too vague 
    - Checks for:
        - Historically common errors, 
        - Adherence to programming standards, and 
        - Consistency with other software artefacts, etc. 
- Organisational resource 
    - Evolve with experience of the organisation
    - Tailored according to the application domain 
- Can be implemented as a spreadsheet 
    - the rows: labelled with the criteria/questions
    - the columns: the results of assessment/answers

#### Example: A Checklist for SW Models

- Completeness
    - Is there any compulsory part of a model element missing? 
    - Is there any optional part of a model element should be included but missing?
    - Is there any diagram missing from the model? 
    - Does the model cover all aspects of the requirements?
    - Does the model cover all use cases and functions of the system? 
- Consistency
    - Is the diagram internally consistent?
    - Is the diagram externally consistent with respect to the other diagrams? (Are the diagrams in a model consistent with each other? )
    - Is the diagram consistent with respect to the textual description of the model? 
    - Is the diagram consistent with the other documents, such as requirements definition, etc.? 
- Comprehensible
    - Can readers understand what each element in the diagram means?
    - Can the reader understand what the diagram means?
- Unambiguous  
    - Are there different possible interpretations of the model elements and their relationships?
    - Is the text annotation ambiguous? 
- Structured
    - Is the diagram well laid out? 
    - Would an alternative lay out of the diagram be easier to understand? 
- Traceable
    - Do the names of the model element link to a related textual document?
    - Have the reasons why the model is constructed in such a way been documented?
- Conformation to standard
    - Is the diagram in the standard graphic notation?
    - Does the interpretation of graphic notation follow the language standard? 

### Consistency and Completeness

A consistency (completeness) constraint is a predicate (or a condition) defined on models. When it is not true, it means that the model is inconsistent (incomplete).

|                                | Consistency Constraints                                                                         | Completeness Constraints                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| ***Meaning***                  | - There is an error in the model due to confliction between different parts of the system       | - Certain pieces of information are missing.<br>- More information should be added into the spec or model |
| ***Consequence of violation*** | - No system will satisfy the specification expressed in the document/model                      | - Many implementations are possible, including those that are not what the user really want               |
| ***Importance***               | To prevent and detect certain types of errors due to <i><u>conflicts in the information</u></i> | To prevent and detect certain types of errors due to <i><u>the lack of information</u></i>                |

### UML Language Defined Constraints

**Example: Constraints on use case diagrams**

- An actor must have a name.
- A Use Case must have a name.
- A use case cannot include use cases that directly or indirectly include it.
- Assume that a use case node A extends use case node B. The use case node A drawn within the scope box must imply that node B is also within the scope box.
- An actor can only have associations to use cases, components, and classes. Furthermore these associations must be binary.

![](img/Pasted_image_20261130083136.png)

#### Example: Constraints on Class Diagrams

- Generalization hierarchies must be directed and acyclic. A classifier cannot be both a transitively general and transitively specific classifier of the same classifier.
- A multiplicity must define at least one valid cardinality that is greater than zero. 
- The lower bound must be a non-negative integer literal. 

![](img/Pasted_image_20261130083229.png)
![](img/Pasted_image_20261130083235.png)

#### Example: Constraints on Sequence Diagrams

- A lifeline must represent an instance of a class.
- If the sending message event and the receiving message event of the same message are on the same lifeline, the sending message event must be ordered before the receiving message event.
- In the case when the Message signature is an Operation, the arguments of the Message must correspond to the parameters of the Operation. A Parameter corresponds to an Argument if the Argument is of the same Class or is a specialization of that of the Parameter.

#### Example: Constraints on State Machines

- A final state cannot have any outgoing transitions.
- A final state has no entry behavior.
- A final state has no exit behavior.
- A final state has no state (doActivity) behavior.
- In a complete state machine, a junction vertex must have at least one incoming and one outgoing transition.
- In a complete state machine, a choice vertex must have at least one incoming and **two** outgoing transition.

#### Example: Completeness Constraints

- A constraint on relationship between class diagram and sequence diagram
    - Every class/object in a sequence diagram must be defined in the class diagram
- A constraint on the relationship between use case diagram and activity diagrams 
    - For each use case, the UML model should contain an activity diagram that defines the interactions between the users and the system

> In use case driven requirements engineering, a typical usage of UML is to define the functional requirements on an information system by a use case diagram and an activity diagram to give details of the requirements on the functions.

### Applicability & Effectiveness of Static Test

- Applicable at early stage of software development, esp. when code is not available
- Widely used in IT industry 
    - Formal review for requirements definitions, designs
    - Inspection of source code
- Applied formally and seriously to maximize the merits and to minimize the problems
    - Highly effective if used properly (can detect around 85% of faults) 
    - Highly depending on human factors (e.g. performance and experience) 

## 2. Process of Dynamic Testing

![](img/Pasted_image_20261130083504.png)

### Test Cases and Test Data

| Test Case                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Test Data                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **An abstract situation in which a test is to be executed**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | **A set of specific data to input into a SUT together with the expected output or behaviour from the software in order to test the SW**                                                                                                                                                                                                                                       |
| **Examples:**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | **Examples:**                                                                                                                                                                                                                                                                                                                                                                 |
| - <span style="color: red">A student</span> uses Oxford Brookes University’s web site to search for <span style="color: red">a course</span> for study<br>- <span style="color: red">A motorist</span> uses Google Map to find the route from <span style="color: red">home</span> to <span style="color: red">a tourist attraction</span><br>- <span style="color: red">A person</span> wants to add <span style="color: red">an event</span> to his/her calendar on <span style="color: red">a specific date</span> at <span style="color: red">a specific location</span> and to invite <span style="color: red">a number of persons</span> to attend the event | - <span style="color: red">John</span> uses Oxford Brookes University’s website to search for the <span style="color: red">undergraduate course on computer science of 2015 entry</span><br>- <span style="color: red">John</span> uses Google Map to find the route from <span style="color: red">10 Downing Street</span> to <span style="color: red">London Bridge</span>. |

> A test data instantiates a test case by providing specific data of the test case.

### Design Test Cases / Data

- Test case/data generation
    - To derive test cases/data from software requirements specification, program code, quality requirements, and intended usage of the system, etc. 
- Test case/data selection
    - To select a subset of test cases/data from an existing set of test cases, which could be previously generated, recorded from previous executions of the system or similar systems, etc. 
- Test case/data prioritization 
    - To give priorities to the test cases/data in a test suite 
        - Classifying test cases/data into different priorities
        - Listing test cases/data from highest priority to the lowest

### Forms of Test Cases/Data

- Input-Output Pairs
    - Each test case/data is a pair of input and expected output
- Interaction Sequence
    - Each test case/data is a sequences of input/output pairs that describes the interaction between the system and its caller
- Interaction Tree (Adaptive test cases)
    - Each test case/data is a tree where branches indicate different possible ways the test can progress forward depending on the outcomes of the previous step(s) in the testing

![](img/Pasted_image_20261130084235.png)

### Test Environment

Test platform is the software and hardware system on which the test is executed.

![](img/Pasted_image_20261130084305.png)

### Test Harness

*[CUT]: code under test  
*[SUT]: Software under test  
*[AUT]: Application under test  

Test harness is the software code written to enable a piece of code under test (CUT) to be executed.

- The common components of a test harness
    - ***Test driver***: The code to call the CUT. It also supplies test data and receives test results. 
    - ***Component stub***: A piece of code use in testing that replace a real software component that the CUT calls
    - ***Inspection code***: The code inserted into the CUT to enable observation of its behaviour during testing
    - ***Test oracle***: The code to check if the observed behaviour is correct
- Implementation of test harness
    - Specially written for a testing task
    - Automated testing tools, e.g. test automation frameworks

### Test Adequacy Criteria

- What is a test adequacy criterion 
    - A rule that determines whether a test is done adequately so that a general and logical conclusion can be drawn about the quality of the software based on test results
- How to use a test adequacy criterion
    - **As a stop rule:**<br>Used during testing process to determine when enough testing has been done and thus the testing can stop.
    - **As a design rule:**<br>Used during test design to determine the test cases/data
    - **As a metrics:**<br>To measure to what extent the test has been done adequately in the range from 0 to 1

### Well-Known Adequacy Criteria

- Statement coverage
    - Every statement in the CUT must be executed at least once during testing
- Branch coverage
    - Every control transfer branch in the CUT must be executed at least once during testing
- Mutation testing <span style="color: red">← <i>The CUT with one fault inserted</i></span>
    - Every mutant of the CUT must be *killed* [+killed] by testing 
- Hyperlink path coverage
    - Every path of hyperlinks in a hypertext system (such as a website) must be traversed during test

[+killed]: *The fault is detected*

![](img/Pasted_image_20261130090827.png)

## 3. Functional Testing

Functional testing aims at verifying and/or validating the correctness of the functions of a software system or its components.

- System level functional testing
    - Against functional requirements
- Component/Unit level functional testing
    - Against the component/unit specification of functionality in the design of the component/unit

### Risk Based Functional Testing

- The basic ideas
    - Functions/use case/scenario may have different weights
    - Test resources should be allocated to the functions/use cases/scenarios accordingly
- The process
    - List all functions/scenarios to be tested
    - Analyse the risk associated with each function/use case/scenario
        - Possible errors 
        - The frequency of the function/use case/scenario to be used
        - Consequences of any occurrence of an error
    - Give priorities to the functions/use cases/scenarios
        - The more serious the consequence or the heavier loss, the higher priority
        - The more frequently used, the higher priority
    - Derivation of test data

#### Example: Use Case Model of Clinic IMS

![](img/Pasted_image_20261130085410.png)

### Analysis of Risks

<center>The Clinic Example</center>

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr>
      <th>Function</th>
      <th>Possible errors</th>
      <th>Consequences</th>
      <th>Priority</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Make appointment</td>
      <td>Double booking</td>
      <td>Patient inconvenience</td>
      <td>Medium</td>
    </tr>
    <tr>
      <td>No booking on available time</td>
      <td>Inefficiency for doctors</td>
      <td>Medium</td>
    </tr>
    <tr>
      <td>Cancel app.</td>
      <td>…</td>
      <td>…</td>
      <td>Low</td>
    </tr>
    <tr>
      <td>Manage app.</td>
      <td>…</td>
      <td>…</td>
      <td>Medium</td>
    </tr>
    <tr>
      <td>Request med.</td>
      <td>…</td>
      <td>…</td>
      <td>High</td>
    </tr>
    <tr>
      <td rowspan="2">Check patient record</td>
      <td>Wrong record displayed</td>
      <td>Cause anxiety<br>Error in treatment</td>
      <td>Very High</td>
    </tr>
    <tr>
      <td>Displayed other patient’s record</td>
      <td>Leak private information</td>
      <td>High</td>
    </tr>
    <tr>
      <td rowspan="2">Update patient record</td>
      <td>Loss of record</td>
      <td rowspan="2">Cause anxiety<br>Error in treatment</td>
      <td>Very High</td>
    </tr>
    <tr>
      <td>Wrong record stored</td>
      <td>Very high</td>
    </tr>
  </tbody>
</table>

### Derivation of Test Cases

<center>Use Case: Make Appointment</center>

| Actor                                                              | System                                                                                       |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| 1) Patient enters their own name and their preferred doctor’s name | 2) After confirming this is a registered patient, displays dates the doctor is in the clinic |
| 3) Selects date                                                    | 4) Displays available appointment                                                            |
| 5) Selects preferred time                                          | 6) Confirms appointment and displays information about parking, etc                          |
| 7) Confirms acceptance of appointment                              |                                                                                              |

- Input: 
    - Patient name, preferred doctor’s name, date, time, confirmation
- Output: 
    - available dates of a doctor, available times
- Stored information: 
    - available dates of a doctor, available times

### Selection of Test Data

<center>Concrete Scenario Description: Making appointment</center>

| Actor                                                               | System                                                                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 1) Patient John enters their name and his preferred doctor’s Walker | 2) Confirm John is a registered patient, displays days the doctor is in the clinic, which is Monday and Wednesday. |
| 3) John selects Monday                                              | 4) Displays available appointments, which is 10:30am, 12:00am, and 3:00pm.                                         |
| 5) John selects 10:30am                                             | 6) Confirms appointment and displays information about parking etc                                                 |
| 7) John confirms the acceptance of appointment                      |                                                                                                                    |

### Derivation of Test Data

<center><h4>The Clinic Example</h4></center>  
<center>Test data derived from the concrete scenario</center>

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr>
      <th></th>
      <th>Variable</th>
      <th>Test Data 1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Input</td>
      <td>patient name</td>
      <td>John</td>
    </tr>
    <tr>
      <td>doctor's name</td>
      <td>Walker</td>
    </tr>
    <tr>
      <td>date</td>
      <td>Monday</td>
    </tr>
    <tr>
      <td>time</td>
      <td>10:30</td>
    </tr>
    <tr>
      <td>confirmation</td>
      <td>True</td>
    </tr>
    <tr>
      <td>Stored info.</td>
      <td>available dates and times</td>
      <td>Monday (10:30, 12:00, 15:00),<br>Wednesday (10:30, 12:00, 15:00)</td>
    </tr>
    <tr>
      <td>Expected Output</td>
      <td>available dates and times</td>
      <td>Monday (10:30, 12:00, 15:00),<br>Wednesday (10:30, 12:00, 15:00)</td>
    </tr>
    <tr>
      <td>Stored info. (Afterwards)</td>
      <td>available dates and times</td>
      <td>Monday (12:00, 15:00),<br>Wednesday (10:30, 12:00, 15:00)</td>
    </tr>
  </tbody>
</table>

## 4. Structural Testing

- Basic Ideas:
    - Use of structural information about the software under test to perform key activities of software testing
        - Deriving test cases and test data
        - Measuring test adequacy
- Principle:
    - An adequate test must thoroughly cover the structure of the software under test, because if an element (relation between elements) in the system is not tested, there is no evidence to say that the element (relation between elements) is correct.

### Software Structural Information

**Structural information:**

- What are the elements in the system, and 
- How are these elements related to each other 

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr>
      <th>Type of Elements</th>
      <th>Relationships between Elements</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Statement</td>
      <td>Control flow</td>
    </tr>
    <tr>
      <td>Data flow</td>
    </tr>
    <tr>
      <td>Procedure/Method</td>
      <td>Procedure call/Method invocation</td>
    </tr>
    <tr>
      <td rowspan="3">Class</td>
      <td>Association</td>
    </tr>
    <tr>
      <td>Inheritance</td>
    </tr>
    <tr>
      <td>Whole-part (composite, aggregate)</td>
    </tr>
    <tr>
      <td>GUI, Web page</td>
      <td>Hyperlink (e.g. web-based applications)</td>
    </tr>
  </tbody>
</table>

### Software Structural Models

- ***Call Graph:*** how procedures/methods call each other
- ***Control flow graph:*** how statements in program code are executed as control passes between them 
- ***Data flow graph:*** how data passes between program code elements (such as statements) during execution
- ***Communication diagram:*** how concurrent processes/threads communicate with each other
- ***Hyperlink Graph:*** how hypertext pages (such as web pages) are linked to each other via hyperlinks
- ***GUI State Transition Diagrams:*** Graphical user interface state changes during human-computer interactions

### Control Flow Adequacy Criteria

- Statement Coverage<br>Definition:<br>A set P of complete paths satisfies statement coverage criterion, if and only if for all feasible [+feasible] nodes n in the flow graph, there is at least one path p in P such that the node n is on the path p. 

> <span style="color: red"><i>The set P represents the executions of the program on a set of test cases</i></span>

[+feasible]: *This means dead code is not required to test. They are not coverable.*

> <span style="color: blue"><i>Two test executions on different test data that follow the same path is regarded as duplicate, and only counts as one path.</i></span>

![](img/Pasted_image_20261130091126.png)

#### Example

- The set of following two paths satisfy the node coverage:
    - p<sub>1</sub> = (a, b, c, e, f, g); 
    - p<sub>2</sub> = (a, b, d, f, g).
- The test set T1 is adequate according to the statement coverage criterion<br>T<sub>1</sub> = {(x=9, y=8, z=10), (x=8, y=9, z=7)}
- There are many adequate sets of paths 
    - q<sub>1</sub> = (a, b, c, f, g), 
    - q<sub>2</sub> = (a, b, d, e, f, g).
- T<sub>2</sub> = {(x=10, y=9, z=8), (x=8, y=9, z=10)} is also adequate

![](img/Pasted_image_20261130091444.png)

### Branch Coverage Criterion

**Definition:**  
A set **P** of complete paths satisfies *branch coverage criterion*, if and only if for <u>all feasible edges <i>e</i></u> in the flow graph, there is at least one path *p* in *P* such that p contains the edge *e*.

> <span style="color: blue"><i>Statement coverage is very weak that it even allows some control transfers untested.</i></span>

#### Example

- The set of following 4 paths satisfy the branch coverage:
- p<sub>1</sub> = (a, b, c, e, f, g)
- p<sub>2</sub> = (a, b, d, f, g)
- q<sub>1</sub> = (a, b, c, f, g)
- q<sub>2</sub> = (a, b, d, e, f, g)
- The test set T<sub>3</sub> is adequate according to the branch coverage criterion<br>T<sub>3</sub> = {(x=9, y=8, z=10), (x=8, y=9, z=7), (x=10, y=9, z=8), (x=8, y=9, z=10)} 

![](img/Pasted_image_20261130092001.png)

### The *Subsumption* Relation

**Motivation:**  
Branch coverage is stronger than statement coverage because if all feasible edges in a flow graph are covered, all feasible nodes are necessarily covered.  
**Definition:**  
An adequacy criterion *A* **subsumes** adequacy criteria *B*, if for all software *S*, a test *T* of *S* is adequate according to *A* implies that *T* is also adequate according to criterion *B*.  
**Example:**  
Branch coverage subsumes [+subsumes] statement coverage  

[+subsumes]:*Every test set that is adequate according to branch coverage must also be adequate according to statement coverage.*

### Cyclomatic Adequacy Criterion

**Definition:** (McCabe, 1976)
A set *P* of complete paths satisfies *cyclomatic adequacy criterion* for testing a flow graph G, if and only if *P* contains at least one set of v(G) independent paths, where v(G) is the cyclomatic number of G.

- Subsumption relations:<br>Cyclomatic adequacy criterion subsumes statement coverage and branch coverage criteria

### Subsumption Relations on Control Flow Test Adequacy Criteria

![](img/Pasted_image_20261130092338.png)

### Importance of the *subsumption* relation

**Intuition underlying subsumption relation:**

If adequacy criterion *A* subsumes *B*, *A* is a stronger test method than *B*, because using *A* means:

1. We need to spend more resource to test the software than using *B*
2. We can gain more confidence in the software that passes testing than using *B*

> <span style="color: blue">Unfortunately, Weyuker and Frankl (1993) proved that statement 2 above is sometimes not true when the adequacy criteria is used in certain ways (especially, when used as design rules).</span>

### Fault Detection Ability

The fault detection ability of a testing method can be measured and compared with other testing methods in a number of different ways.

- Probability of detecting at least one fault in the software when it is tested on an adequate test set
- Expected number of faults to be detected on an adequate test
- Expected number of test cases to be executed before detecting the first fault (*assume test cases are prioritized and linear ordered*)

### A Theorem About Subsumes Relation

**Theorem:**

If adequacy criteria are used as stop rules, adequacy criterion *A* subsumes *B* implies that:

- Using *A* in testing has better fault detection ability than using *B* in both measures of the *probability of detecting at least one fault and the expected number of faults to be detected*. 
- Using *A* in testing means require more testing resource than using *B* (assume that each test case requires the same amount of resource). 

> <span style="color: blue">Zhu, H., A formal analysis of the subsume relation between software test adequacy criteria, IEEE Transactions on Software Engineering, Vol. 22, No. 4, April 1996, pp248~255.</span>

## 5. Fault-Based Testing

<center><h4>Basic Ideas of Fault-based Testing</h4></center>

- Test cases are selected in order to detect a set of known (or potential) faults 
- Test adequacy are measured according to the test set’s ability to detect a set of known or potential faults
- Using statistical inferences, one can estimate the number of faults remaining in the sw.

### Monte-Carlo Method

- How many fishes are there in a pond? 
    - Catch a few fishes in the pond, say 10.
    - Mark the fishes and return them to the pond.
    - Catch a few fish again the next day, say 12.
    - Count how many of the fishes of the second catch are marked, say 3.
    - Can you estimate the total number of fishes in the pond?

$$
\begin{align}
&\text{Probability of catching a marked fish} \\
&= \frac{\text{number of marked fishes}}{\text{total number of fishes}} \\
&= \frac{\text{number of marked fishes in the second catch}}{\text{number of fishes in the second catch}}
\end{align}
$$

$$
\frac{10}{Total}=\frac{3}{12}
$$

![](img/Pasted_image_20261130093746.png)

### Error-Seeding

- Artificial faults (<span style="color: red"><i>Seeded faults</i></span>) are planted into the program under test
    - in some suitable random fashion 
    - unknown to the tester
    - representative of the inherent faults in the program 
- The software is tested such that 
    - the inherent faults and seeded faults (<span style="color: red"><i>in terms of the difficulty to detect</i></span>) discovered are counted separately
        - Let $r$ be the ratio of the number of seeded faults found to the total number of seeded faults. 
        - Let $f$ is the number of inherent faults found by testing
- The number of inherent faults in the program is predicted to be $\frac{f}{r}$
- The ratio $r$ also used to measure test adequacy 

![](img/Pasted_image_20261130094203.png)

### Mutation Testing

- Generation of mutants
- Construction of a collection of alternative programs (called <span style="color: #000090"><b><i>mutants</b></i></span>) (that each differs from the original program in one place) by applying a set of operators (called <span style="color: #000090"><b><i>mutation operators</b></i></span>)  
- Each mutant is then executed on each test case in the test set *T*
    - If there is at least one test case in *T* on which the original program *P* and a mutant program produce different responses: <span style="color: #000090"><b>the mutant is <i>dead</i></b></span>, or <span style="color: #000090"><b><i>killed</i> by the test case</b></span>
    - If on all test cases in *T*, the original and the mutant produces same result: <span style="color: #000090"><b>the mutant remains <i>alive</i></b></span>

<p style="text-align: right; color: red">[DeMillo <i>et al.</i> 1978]</p>

#### Mutation Score

The mutation score is a metrics of test adequacy which is calculated according to the following equation:

$$
\text{Mutation Score} = \frac{D}{M - E}
$$

where 
- $D$ is the number of dead mutants, 
- $M$ is the total number of mutants, 
- $E$ is the number of equivalent mutants.

> <span style="color: #000090">If a large proportion of mutants remains alive after testing, then it is clear that on the basis of these test results alone we have no reason to believe that the program is correct rather than to believe that any of the live mutants is correct.</span>

#### Mutation Operators

- A mutation operator is a syntactic transformation which produces a mutant when applied to the program under test. 
    - Each operator applies to a certain type of syntactic structure in the program
    - It replaces a fragment of program code with a “*non-equivalent*” [+non-equivalent] one
    - It models a type of faults that may be in the program
- Example
    - Replace the expression "<span style="color: blue">a&gt;b</span>" with "<span style="color: blue">a&lt;b</span>" , or "<span style="color: blue">a=b</span>", or "<span style="color: blue">a≤b</span>", or "<span style="color: blue">a≥b</span>", or "<span style="color: blue">a≠b</span>" 

[+non-equivalent]: Supposed to be non-equivalent, but cannot guarantee

#### An Example of Mutant

| Original Program                                                                                                                                                                                              | Mutant                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Procedure Greatest-Common-Divisor;                                                                                                                                                                            | Procedure Greatest-Common-Divisor;                                                                                                                                                                             |
| `   var x, y: integer;`<br>`	begin`<br>`		input (x,y);`<br>`		while (x>0 and y>0) do`<br>`			if (x>y)`<br>`			then x:= x-y`<br>`			else y:= y-x`<br>`			endif`<br>`		endwhile;`<br>`		output (x+y);`<br>`end` | `   var x, y: integer;`<br>`	begin`<br>`		input (x,y);`<br>`		while (x>0 and y>0) do`<br>`			if (x<y)`<br>`			then x:= x-y`<br>`			else y:= y-x`<br>`			endif`<br>`		endwhile;`<br>`		output (x+y);`<br>`	end` |

![](img/Pasted_image_20261130104007.png)

## Further Readings

- Graham, D, Van Veenendaal, E, Evans, I and Black, R., ***Foundations of Software Testing: ISTQB Certification.*** Thomson, 2007.
    - *Chapter* 3: Static Techniques, pp57-75.
- Yourdon, E., ***Structured Walkthroughs*** (4th ed.). Prentice-Hall International, Englewood Cliffs, London, 1989.
- Gild, T. and Gramham, D., ***Software Inspection***, Addison-Wesley, 1993.
- Ian Sommerville, ***Software Engineering***, 10th Edition, Pearson Education, 2015.
    - Chapter 8: Software Testing, pp226 - 254.
- Aditya Mathur, ***Foundation of Software Testing***, Pearson Education, 2008. (*In depth textbook on software testing*)
- Kung, D. and Zhu, H., ***Software Verification And Validation***, <u>Encyclopedia of Computer Science and Engineering</u>, John Wiley & Sons, Inc., February 2009. ISBN: 978-0-471-38393-2.

Source:
<a href="/obu/level6/software-engineering/week9/CHC6173-2022-Lecture%209%20-%20Software%20Verification%20Validation%20and%20Test.pptx" class="office-preview">
  CHC6173-2022-Lecture 9 - Software Verification Validation and Test.pptx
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
