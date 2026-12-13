---
title: "Lecture 10: Static Verification and Validation Techniques and Methods"
published: 2026-12-08
publishedAt: 2026-12-08T14:30:00+08:00
description: "Understanding the principles of various static validation and verification techniques; Practical skill of static validation and verification techniques and methods."
image: "./152797456.png"
tags: ["Verification", "Validation"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## This Week’s Learning Outcomes

- Understanding the principles of various static validation and verification techniques
    - Applicability
    - Roles in software development
    - Key factors of success
- Practical skill of static validation and verification techniques and methods
    - Formal review and inspection
    - Paraphrasing 
    - Prototyping 
    - Animation

## Review: Validation and Verification

| Validation                                                                                                                                                                                                                                                                                                             | Verification                                                                                                                                                                                                                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *Whether the developed system is what the user wanted.*                                                                                                                                                                                                                                                                | *Whether the developed system is what have been specified*                                                                                                                                                                                                                                                                            |
| - To prove that a system satisfies users’ requirements<br>- Users’ requirements may or may not be elicited <br>- Users’ requirements may or may not be documented accurately and completely<br>- Whether or not users’ requirements are satisfied cannot be formally proved<br>- Users’ requirements change frequently | - To prove that a program is consistent with respect to the specification. <br>- A program formally proved to be consistent w.r.t. a specification can still fail to satisfy users’ requirements<br>- Consistency between software artefacts can be formally defined and proved<br>- Program can be derived from from a specification |

## Overview of Static V&V Techniques and Methods

- Review
    - Read and comments on the documents 
    - Typical technique: Walk-through
- Inspection
    - Assess documents according to a set of criteria
    - Typical technique: Checklist
- Prototyping 
    - Develop a prototype system 
    - Typical technique: Graphic user interface prototype
- Animation
    - Animate the execution of the systems as represented in formal models
    - Typical technique: Symbolic execution of formal specifications
- Paraphrase graphic and/or formal models
    - Translate graphic and/or formal models into natural language to enable review and inspection by non-expert stakeholders
    - Typical technique: Activity list

## Formal Reviews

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

## Peer reviews

- Step-by-step technique
    - Draw diagrams
    - Explain
    - Notice how you feel
- Related to other techniques
    - Buddy checking
    - Pair programming
    - Cardboard programmer

- Non-goals
    - Project tracking
    - Phase-exit checkpoint
    - Education
    - Personal assessment

## Walk Through

- An effective static analysis technique for formal review 
- Suitable for requirements models, designs and source code, etc. 
- The basic idea
    - Test data are selected and the software is simulated manually. 
    - The test data are "walked through" the system, with intermediate results kept on a blackboard or a sheet of paper
- The key issues:
    - Keep the test data simple
    - Encourage discussion, not just to complete the simulation 
    - Most errors are discovered by questioning the developer's decisions, rather than by examining the test data

### Example: Walk-through a Model (The Clinic)

- Behaviour state machine for the Patient class

![](img/Pasted_image_20261208143107.png)

## Test Case: An Unhealthy Patient Admitted

| State             | Event           | Condition            | Action            | New state         | Questions to ask                                                                                                                        |
| ----------------- | --------------- | -------------------- | ----------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Start             | Enters Hospital | null                 | null              | Waiting           |                                                                                                                                         |
| Waiting           | Checks in       | null                 | null              | Admitted          | Is there any condition for the patient to be admitted?<br><br>What does the patient need to do to be admitted?                          |
| Admitted          | null            | Diagnosis =Unhealthy | Medical Treatment | Under observation | How could diagnosis be known?<br><br>What event trigs the transition to happen?                                                         |
| Under observation | null            | Diagnosis =Healthy   | null              | Released          | What do the patient and the system need to do to become released?                                                                       |
| Released          | Time > 2 weeks  | null                 | null              | Finish            | What does it mean when it reaches the finish state?<br><br>Is the time of 2 weeks long enough or too long for the record to be deleted? |

## Inspections

- A step-by-step reading of the software engineering product, with each step checked against a predetermined list of criteria, called *check list*.
- These criteria usually include checks for historically common errors, adherence to programming standards, and consistency with program specifications.
- Inspection requires a team of testers including the software developer.
- The developer narrates the reading of the product and finds many errors just by the simple review act of reading aloud.
- Other errors are determined as a result of discussion with team members and by applying the checklist.

## Checklist

- A list of questions which the analyst uses to assess each requirement
    - Should not be too vague
- Organisational resource
    - must evolve with experience of requirement analysis process
- Can be implemented as a spreadsheet
    - the rows: labelled with the requirements identifiers
    - the columns: the checklist items

### Example 1: A Checklist for Req. Definitions

- Complete
    - Does the checker know of any missing requirements?
    - Is there any information missing from individual requirement description?
- Consistent
    - Do the descriptions of different requirements include contradictions?
- Comprehensible
    - Can readers of the document understand what the requirements mean?
- Unambiguous  
    - Are there different possible interpretations of the requirements?
- Structured
    - Are the descriptions of requirements organised so that related requirements are grouped?
    - Would an alternative structure be easier to understand?
- Traceable
    - Are the requirements unambiguously identified
    - Do they include links to related requirements and the reasons why these requirements have been included?
- Conformation to standard
    - Does the requirements document as a whole and do the individual requirements conform to defined standards?

### Example 2: A Checklist for SW Models

- Complete
    - Is there any compulsory part of a model element missing?
    - Is there any optional part of a model element should be included but missing?
    - Is there any diagram missing from the model?
    - Does the model cover all aspects of the requirements?
    - Does the model cover all use cases and functions of the system?
- Consistent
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

## Paraphrase Graphic Models

- General idea
    - If a system’s requirements are modelled in graphic or formal notations, the model is systematically converted into a natural language representation
    - Errors in the graphic diagrams are found by reading and examining the corresponding natural language description.
- Key benefits
    - Enables communication to stakeholders who are not familiar with the graphic and/or formal notations
    - Effective way to detect errors, inconsistency and incompleteness in models, where information is spread over a number of diagrams in multiple-view modelling such as UML

## Format for Paraphrasing Models

<center>An activity list</center>
- A list of sentences in natural language 
- Extension of scenario descriptions with internal activities
- Description of the system’s dynamic behaviour in a particular scenario<br>(a) how information is exchanged between components of the software as well as between components and the actors in its environment;<br>(b) what sequence of computations are performed by the components;<br>(c) how the software reacts to stimuli from its environment;<br>(d) how internal states of the software are updated and affect the behaviour of the system.

## Structure of Sentences for Paraphrasing

![](img/Pasted_image_20261208151152.png)

### Example: Buying A Book Online

![](img/Pasted_image_20261208151232.png)

### Example of Activity List: Buying a Book Online

A buyer of Actor Buyer sends searchBook message with keywords to a ClientGUI object;  
The ClientGUI object send the searchBook message with the keywords to the server of Bookshop;  
The server of Bookshop sends back a list of titles to the ClientGUI object;  
The ClientGUI object displays the List of titles on screen;  
The buyer sends checkAvailability message with a title to The ClientGUI object;  
The ClientGUI object send the CheckAvailability message with the title to the server of Bookshop;  
The serve sends title available message to ClientGUI object;  
The ClientGUI object displays Tile Available on screen;  
The buyer send a place order message with a title and quantity to the ClientGUI object;  
The ClientGUI object sends a requent customer detail message to the buyer;  
The buyer inputs customer details to the ClientGUI object;  
The ClientGUI object send a DeliveryAddress message to the Customer Manager object;  
The ClientGUI displays message of request payment on screen;  
The buyer input payment with a credit card detail to the ClientGUI object;  
The CleintGUI object sends Payment message to the CustomerManager object;  
The ClientGUI object display a message of purchase confirmed on screen;  

## Prototyping Software Systems

- In general:
    - an early sample, model, or release of a product built to test a concept or process or to act as a thing to be replicated or learned from.
- In software engineering:
    - A working model of (possibly a part of) software system, which emphasizes certain aspects and is built relatively cheaply
        - Using very high-level languages (executable but inefficient)
        - With less functionality, but focusing on certain quality attributes, such as speed and robustness

## Animation of Formal Specifications

- To derive the required output by mechanically evaluation of the formal specification in mathematical notation
- Applicable if there is a formal specification in mathematical notation or well-defined 
- Supported by tools, e.g.
    - The B method: specifications are executable 
    - Petri-nets: specification can be executed by interpreting the dynamic semantics

## Summary

- Technical skills of static V&V
    - Formal review (walk through)
    - Inspection (check list, esp. consistency and completeness constraints)
    - Paraphrasing formal specs and models
    - Prototyping
    - Animation of formal specs and models
- Theory about static V&V
    - Applicable at early stage of software development, esp. when code is not available
    - Applied formally to maximize the merits and to minimize the problems
        - Highly effective if used properly (can detect around 85% of faults)
        - Highly depending on human factors (e.g. performance and experience)

Source: [chc6072-lecture10.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fchc6072-lecture10_3.pptx&wdOrigin=BROWSELINK)
