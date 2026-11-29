---
title: "Software Quality Models and Software Metrics"
published: 2026-11-23
publishedAt: 2026-11-23T08:10:00+08:00
description: "Software quality models, General theory of measurement and metrics, Software metrics."
image: "./145498442.jpg"
tags: ["Software Quality Models", "Software Metrics"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

## This Week’s Learning Outcomes

Part 1: Software quality models
- Hierarchical models
- Relational models

Part 2: General theory of measurement and metrics
- Representation theory of measurement
- Scale types
- Meaningfulness of statements and data processing

Part 3: Software metrics
- Size and Complexity metrics
- Software quality metrics
- Test adequacy metrics
- Reliability metrics

## The Notion of Quality

<center><h3>What is Quality? Garvin’s Theory</h3></center>
<h3>Quality depends on the viewpoint</h3>

- **Transcendent view**: Quality is universally recognisable. It is related to a comparison of features and characteristics of products.
- **Product-based view**: Quality is a precise and measurable variable. Differences in quality reflect the differences in quantities of some product attributes.
- **User-based view**: Quality is the fitness of intended uses.
- **Manufacturing-based view**: Quality is conformation to the specifications.
- **Value-based view**: A quality product is one that provides performance at an acceptable price or conformance at an acceptable cost.

## Software Quality Models

- Models about software quality in terms of 
    - The factors that affect software quality
        - Attributes directly indicate the quality of the system, e.g. reliability, correctness, user friendliness, etc.  
        - Attributes indirectly related to quality, e.g. internal complexity, etc. 
    - The interrelations between the factors
        - Causality models: 
            - Causal relationship, in terms of stereo-type relations
        - Quantitative models: 
            - Quantitative relations expressed as numerical functions, 
            - Numerical values of the basic attributes are given, e.g. through using metrics/measurements
            - The overall quality in an attribute on a more high level of abstraction is calculated numerically

### Hierarchical Models of SQ

- A set of quality related properties organised into a hierarchical structure
    - Decompose quality into a number of quality attributes, quality attributes into a number of factors, and then a number of measures, etc. 
    - Represent positive causal relationship
- Examples: 
    - McCall model (1977)
    - Boehm model (1978)
    - ISO models (ISO 9126:1992, ISO/IEC 25010:2011)
    - Bansiya-Davis model of OO designs (2002), etc.

#### McCall’s Model

![](img/Pasted_image_20261123081633.png)

#### ISO 9126 Model

```mermaid
flowchart LR
    A["Software quality"] --- B["Functionality"]
    A --- C["Reliability"]
    A --- D["Usability"]
    A --- E["Efficiency"]
    A --- F["Maintainability"]
    A --- G["Portability"]

    B --- B1["Suitability"]
    B --- B2["Accuracy"]
    B --- B3["Interoperability"]
    B --- B4["Compliance"]
    B --- B5["Security"]

    C --- C1["Maturity"]
    C --- C2["Fault tolerance"]
    C --- C3["Recoverability"]

    D --- D1["Understandability"]
    D --- D2["Learnability"]
    D --- D3["Operability"]

    E --- E1["Time behaviour"]
    E --- E2["Resource behaviour"]

    F --- F1["Analysability"]
    F --- F2["Changeability"]
    F --- F3["Stability"]
    F --- F4["Testability"]

    G --- G1["Adaptability"]
    G --- G2["Installability"]
    G --- G3["Conformance"]
    G --- G4["Replaceability"]

    %% 给最右侧节点设置虚线边框
    style B1 stroke-dasharray:5 5
    style B2 stroke-dasharray:5 5
    style B3 stroke-dasharray:5 5
    style B4 stroke-dasharray:5 5
    style B5 stroke-dasharray:5 5

    style C1 stroke-dasharray:5 5
    style C2 stroke-dasharray:5 5
    style C3 stroke-dasharray:5 5

    style D1 stroke-dasharray:5 5
    style D2 stroke-dasharray:5 5
    style D3 stroke-dasharray:5 5

    style E1 stroke-dasharray:5 5
    style E2 stroke-dasharray:5 5

    style F1 stroke-dasharray:5 5
    style F2 stroke-dasharray:5 5
    style F3 stroke-dasharray:5 5
    style F4 stroke-dasharray:5 5

    style G1 stroke-dasharray:5 5
    style G2 stroke-dasharray:5 5
    style G3 stroke-dasharray:5 5
    style G4 stroke-dasharray:5 5
```

![](img/Pasted_image_20261123082102.png)

#### ISO/IEC 25010:2011 Model

```mermaid
flowchart TD
    A["System/Software<br/>Product Quality"] --- B1["Functional<br/>Suitability"]
    A --- B2["Performance<br/>efficiency"]
    A --- B3["Compatibility"]
    A --- B4["Usability"]
    A --- B5["Reliability"]
    A --- B6["Security"]
    A --- B7["Maintain-<br/>ability"]
    A --- B8["Portability"]

    B1 --- C11["Functional<br/>completeness"]
    B1 --- C12["Functional<br/>correctness"]
    B1 --- C13["Functional<br/>appropriateness"]

    B2 --- C21["Time-behaviour"]
    B2 --- C22["Resource utilisation"]
    B2 --- C23["Capacity"]

    B3 --- C31["Co-existence"]
    B3 --- C32["Interoperability"]

    B4 --- C41["Appropriateness<br/>recognisability"]
    B4 --- C42["Learnability"]
    B4 --- C43["Operability"]
    B4 --- C44["User error<br/>protection"]
    B4 --- C45["User interface<br/>aesthetics"]
    B4 --- C46["Accessibility"]

    B5 --- C51["Maturity"]
    B5 --- C52["Availability"]
    B5 --- C53["Fault tolerance"]
    B5 --- C54["Recoverability"]

    B6 --- C61["Confidentiality"]
    B6 --- C62["Integrity"]
    B6 --- C63["Non-repudiation"]
    B6 --- C64["Accountability"]
    B6 --- C65["Authenticity"]

    B7 --- C71["Modularity"]
    B7 --- C72["Reusability"]
    B7 --- C73["Analysability"]
    B7 --- C74["Modifiability"]
    B7 --- C75["Testability"]

    B8 --- C81["Adaptability"]
    B8 --- C82["Installability"]
    B8 --- C83["Replaceability"]
```

![](img/Pasted_image_20261123082428.png)

```mermaid
flowchart TD
    A["Quality<br/>In Use"] --- B1["Effectiveness"]
    A --- B2["Efficiency"]
    A --- B3["Satisfaction"]
    A --- B4["Freedom<br/>from risk"]
    A --- B5["Context coverage"]

    B1 --- C11["Effectiveness"]

    B2 --- C21["Efficiency"]

    B3 --- C31["Usefulness"]
    B3 --- C32["Trust"]
    B3 --- C33["Pleasure"]
    B3 --- C34["Comfort"]

    B4 --- C41["Economic risk<br/>mitigation"]
    B4 --- C42["Health and<br/>safety risk<br/>mitigation"]
    B4 --- C43["Environmental<br/>risk mitigation"]

    B5 --- C51["Context<br/>completeness"]
    B5 --- C52["Flexibility"]

    %% 叶子节点虚线边框，和前面两张图风格统一
    style C11 stroke-dasharray:5 5
    style C21 stroke-dasharray:5 5
    style C31 stroke-dasharray:5 5
    style C32 stroke-dasharray:5 5
    style C33 stroke-dasharray:5 5
    style C34 stroke-dasharray:5 5
    style C41 stroke-dasharray:5 5
    style C42 stroke-dasharray:5 5
    style C43 stroke-dasharray:5 5
    style C51 stroke-dasharray:5 5
    style C52 stroke-dasharray:5 5
```

![](img/Pasted_image_20261123082434.png)

> <span style="color: blue">Two hierarchical models in two different perspectives</span>

### Relational Models of SQ

- A quality model consists of:
    - A number of quality attributes and factors, etc. 
    - A set of stereo types of relationships between them, normally include 
        - Positive relation: High on one aspect of quality implies inevitably high on the other
        - Negative relation: High on one aspect of quality implies inevitably low on the other
        - Neutral relation: High or low on one aspect of quality does not imply on the other aspect the quality is high or low. 
- Examples:
    - Perry model (1991)
    - Gillies model (1992, 1997)

#### Perry’s Model

![](img/Pasted_image_20261123082635.png)

### Laws of Software Quality

- **Attribute Inequality**: <br>Quality attributes are not always of equal importance. Some quality attributes are more important than others. 
- **Domain dependence**: <br>An attribute may have different importance in different software systems. 
- **Time Variability**: <br>The importance of a quality attribute for a given software may change as time goes by 
- **Value Subjectivity**: <br>Different people may have different views on quality even for the same software system. 
- **Relationship Complexity**: <br>Relationships between attributes are very complicated; not simply positive or negative. 

### Uses of Software Quality Models

- Provide a general guideline for elicitation and specification of quality requirements:
    - What to be elicited on the quality aspect
    - How to organise the documents of quality requirements
    - Where to identified conflict of requirements on quality aspects
- Provide a general guideline for software design to address quality requirements: 
    - How to improve quality on a certain quality attribute 
    - Where trade-off should be made
    - What are the consequences of improving or decreasing on a certain aspect of quality

## What is measurement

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
        - *Clothing size*: small, medium, large, X large;

#### Representational Theory of Measurement

![](img/Pasted_image_20261123083450.png)

##### Example: Heights of Persons

- Empirical Relation
    - Q (Entities): human bodies;
    - R (relations): 
        - R<sub>1</sub>(x<sub>1</sub>, x<sub>2</sub>): x<sub>1</sub> is taller than x<sub>2</sub>, <span style="color: blue">e.g. Hong is taller than John</span>
        - R<sub>2</sub>(x<sub>1</sub>, x<sub>2</sub>, x<sub>3</sub>): if x<sub>1</sub> stands on the head of x<sub>2</sub> is of the same height of x<sub>3</sub>. 
- Numerical Relation: 
    - N (numerical values): positive real numbers (cm);
    - P (relation on numbers): 
        - P<sub>1</sub>(v<sub>1</sub>, v<sub>2</sub>):  v<sub>1</sub> > v<sub>2</sub>
        - P<sub>2</sub>(v<sub>1</sub>, v<sub>2</sub>, v<sub>3</sub>): v<sub>1</sub> + v<sub>2</sub>, = v<sub>3</sub>

---

![](img/Pasted_image_20261123084011.png)

#### Valid Measurement

- Definition: 
- Given an empirical world ***Q*** = (*Q*, *R*), a mapping *M* from Q to a formal numerical relation world ***N*** = (*N*, *P*) that satisfies the <span style="color: red">representation condition</span> is a <span style="color: red">valid</span> measurement. 
- Uniqueness of measurement? 
- There may be many different formal numerical systems **N** = (*N*, *P*) and valid mappings *M* from ***Q*** to ***N***. 
- For example, measuring human body’s height in *centimeters*, *inches*, etc. 

---

![](img/Pasted_image_20261123084451.png)

### Admissible Transformations

- Definition: 
    - Let ***Q*** = (*Q*, *R*) be a given empirical relation system
    - ***N*** = (*N*, *P*) and ***N’*** = (*N’*, *P’*) be two formal numerical relation systems with mappings *M* and *M’* be valid measurements of ***Q***, respectively. 
    - We say that a function $\phi$: $N \rightarrow N’$  *is an admissible transformation*, if for all *x* in *Q*, we have that

$$M’(x) = \phi(M(x))$$
> <span style="color: red">Admissible transformation: Conversion from one measure to another</span>

- Example: 
    - Height in Centimeter = 2.54 × Height in Inch 

$$\textcolor{blue}{\phi(x) = 2.54} \times \textcolor{blue}{x}$$

![](img/Pasted_image_20261123090516.png)

### Regularity of Measurements

- **Definition**: <br>Let (***Q***, ***N***, *M*) be a valid measurement of empirical relation system ***Q***.  We say that the measurement *M* of ***Q*** is <span style="color: red">regular</span>, if for all valid measurements (***Q***, ***N’***, *M’*) of ***Q***, there is an admissible transformation from *M* to *M’*. 
- **Roberts-Franke Theorem**: <br>A scale (***Q***, ***N***, *M*) is regular, *if and only if* for all valid measurement (***Q***, ***N’***, *M’*) , for all *a* and *b* in *Q*, we have that

$$M(a) = M(b) <==> M’(a)=M’(b)$$

> <span style="color: red">The triple (<i><b>Q</b>, <b>N</b>, M</i>) is called a <i><b>scale</b></i>.</span>

### Scale Types

- The kind of admissible transformations of a scale characterizes the <span style="color: red">scale type</span> of the measurement. It is a key feature of the measurement. 

| Scale Type | Admissible transformations        | Example                                      |
| ---------- | --------------------------------- | -------------------------------------------- |
| Nominal    | One-to-one mapping                | Classification of types of fault in software |
| Ordinal    | Monotonically increasing function | IQ                                           |
| Interval   | M’=aM+b                           | Time, Temperature                            |
| Ratio      | M’=aM, (a>0)                      | Length, Weight                               |
| Absolute   | M’ = M                            | Counting entities, LOC                       |

### Statement’s Meaningfulness

- Statements involving measurement<br><span style="color: red"><i>Are these statements meaningful?</i></span>
    - John is twice as tall as Smith
    - The age of the President of the United States is 71
    - Today’s temperature is twice of the temperature of yesterday
    - The cost (in terms of money) of fixing a bug in a program code is twice as the cost of fixing a fault in requirements specification
    - The size of the program is 100 LOC
- **Definition**: A statement involving measurement is meaningful if its truth value is <span style="color: red"><b>invariant</b></span> of admissible transformations. 
- For example: 
    - *Height*(*John*) = 2 *Height*(*Smith*)<br><span style="color: red"><i>This statement is meaningful! Proof:</i></span>
    - *Height’*(*x*) =  $\alpha$ *Height*(*x*) 
        - ==> *Height*’(*John*) = 2 *Height*’(*Smith*)

![](img/Pasted_image_20261123090452.png)

### Meaningfulness of Statistical Processing of Measured Data

| Statistical Statement  | Ordinal | Interval | Ratio |
| ---------------------- | ------- | -------- | ----- |
| Avg(x) = w             | No      | Yes      | Yes   |
| Avg(x) = Avg(y)        | No      | Yes      | Yes   |
| Avg(x)=Avg(y) + w      | No      | No       | Yes   |
| Avg(x) +w = Avg(y) + v | No      | Yes      | Yes   |
| Median(x) = w          | Yes     | Yes      | Yes   |
| StD(x)= w              | No      | No       | Yes   |
| StD(x) = w StD(y)      | No      | Yes      | Yes   |
| StD(x) = w Avg(x)      | No      | No       | Yes   |

### Indirect Measurement

An entity on a complex attribute can be measured indirectly by measuring a number of sub-attributes and calculating the result from them using a well-defined formula.

- Example:
- Density *d* of physical objects: *d* = *m/V* <br>where *m* is the mass and *V* is the volume. 
- Test efficiency *TE* = *D/E*,<br>where *D* is the number of defects discovered in testing, *E* is the effort measured in person months.

#### Meaningfulness of Indirect Measurement

- The definition of an indirect measurement is in fact a statement of measurements that asserts the two sides of the definition equation is equal.
- Meaningfulness of an indirect measurement should be judged according to the criterion of the meaningfulness of statements that involves measurement
- Example: 
    - Software Resource Prediction Model (Walston & Felix, 1977): 

$$E = \alpha S^\beta$$

where, *S* is lines of code, *E* is in person months, $\alpha$ and $\beta$ are constants, e.g. $\alpha$=5.2, $\beta$=0.91.  
Both *S* and *E* are ratio scales, but the measurement is not invariant under the transformation *S* --> *a S*. (DeMillo&Lipton, 1981) 

#### Software Measurement and Metrics

- Types of entities
    - *Process*: Measuring the attributes of the development process
        - E.g. the cost, risk, effort, time, completion ratio
    - *Product*: Measuring the attributes of the produced artifacts
        - E.g. the quality and size of program code, models, specification, test cases, etc. 
    - *Resource usage*: Measuring attributes of the usages of resources by the development activities 
        - E.g. the productivity of developer and team, the effectiveness of method, and tools, etc. 
- Types of attributes 
    - *Internal*: measured purely in terms of the entity itself
    - *External*: measured with respect to how entity relates to its environment
- Purposes of measurement
    - To understand the *current state*
    - To predict the *future situation*

## Uses of Measurement in SE

- Understanding
    - Measuring various attributes of software development process and artifacts helps us to understand what is happening during the development and maintenance
- Control
    - Measurement allows us to control what is happening on a project through understanding the current state and predicting what is like to happen, and then make changes to process and/or product
- Improvement
    - Measurement encourage improvement of process and product through:
        - objectively measuring achievement and identifying problems 
        - optimization of planning and resource allocation

> <span style="color: blue"><b>Glib’s Principle of Fuzzy Targets</b>: Projects without clear goals will not achieve their goals clearly.</span>  
> <span style="color: blue"><b>DeMarco’s Rule</b>: You can neither control nor predict what you cannot measure.</span>

### Measurement of SW Size

- Internal aspects:
    - *Length*: the physical size
    - *Functionality*: what the software provides 
    - *Complexity*: the size of the underlying problem that the software solves
    - *Reuse*: the extent to which the software is genuinely new
- External aspects:
    - *Effort*: the effort required to generate the software 
    - *Productivity*: the capability of developer to produce the software in a unit of time 
    - *Cost*: the required resource to generate the software

### Measurement of SW Length

- Length of Code
    - Lines of Code (LOC): the most used measurement of the length of source code. 
        - Some lines of code are different from others:
        - Blank lines
        - Comment lines
        - Data type declarations
        - Lines that contain several separate instructions<br><span style="color: #000090">One count of LOC can be as much as five times larger than another, because of different counting techniques. (Jones 1986)</span>
    - Effective Lines of Code (also known as non-commented lines of code NCLOC) 
        - Hewllet-Packard definition of LOC (Grady & Caswell, 1987)
    - Comment Lines of Code (CLOC)
    - Total Length LOC = CLOC + NCLOC
    - A useful indirect measure: density of comments
    - Density of Comment = CLOC/LOC

![](img/Pasted_image_20261123093125.png)

### Measurement of SW Complexity

Aspects of SW Complexity

- Problem complexity: 
    - Computational complexity, measures the complexity of the underlying problem, for example, NP complete problem
- Algorithmic complexity:
    - Complexity of the algorithm implemented to solve the problem
    - Measured by Big O / Big Ω notation
- Structural complexity:
    - Complexity of the structure of the software that implements the algorithms
    - For example: control flow structure, hierarchical structure, modular structure, etc. 
- Cognitive complexity:
    - The effort required to understand the software, also known as comprehensibility 

### Object-Oriented Metrics

- Weighted methods per class (WMC)
- For a class *C* with methods m<sub>1</sub>, m<sub>2</sub>, …, m<sub>n</sub>, which are weighted with complexities c<sub>1</sub>, c<sub>2</sub>, …, c<sub>n</sub>, respectively, the measure is: 

$$WMC(C)=\sum_{i=1}^{n}c_i$$

- Depth of inheritance tree (DIT)
- Number of Children (NOC) 
- Coupling between object classes (CBO): the number of other classes to which the class is coupled.
- Response for class (RFC): the number of local method calls plus the number of methods called by local methods
- Lack of cohesion metric (LCOM): the number of disjoint (non-intersecting) sets of local methods
    - The cohesion of a class is characterised by how closely the local methods are related to the local instance variables in the class

### Flow Graph

Definition:

- A *flow graph* is a directed graph *G* = <*N*, *E*>, 
    - N is a finite set of *nodes* 
    - E is a finite set of directed edges between nodes
- The graph G must also satisfy the following constraints
    - There is a unique *entry* node, which has no inward edge, and a unique *exit* node, which has no outward edges
    - Every node in the graph must be on a path from the entry node to the exit node

#### Flow Graph Model of Program

- Nodes:  
    - Each node represents a <span style="color: blue"><b>linear sequence</b></span> of computations<br><span style="color: red"><i>No jump into the middle of the code<br>No jump from the middle of the code</i></span>
- Edges:
    - Each edge represents the transfer of control from one node to another 
    - Some edges are associated with a predicate that represents the <span style="color: blue"><b>condition of the control transfer</b></span><br><span style="color: red"><i>It must be true for control to be transferred during execution.</i></span>
- Execution of program
    - Each execution of the program follows a path from the entry node to the exit node (a complete path)

![](img/Pasted_image_20261123095924.png)

##### Example: Flow Graph

![](img/Pasted_image_20261123100123.png)

#### Deriving Flow Graph From Code

![](img/Pasted_image_20261123100222.png)

---

![](img/Pasted_image_20261123100255.png)

##### Example

The following program computes the greatest common divisor of two natural numbers using Euclid's algorithm

```
Begin
    input(x,y);
    while (x>0 and y>0) do
        if (x>y) 
        then x:=x-y 
        else y:=y-x endif
    endwhile;
    output(x+y)
End
```

---

![](img/Pasted_image_20261123100358.png)

---

![](img/Pasted_image_20261123100423.png)

---

![](img/Pasted_image_20261123100450.png)

---

Final result

![](img/Pasted_image_20261123100531.png)

#### Representation of Paths as Vectors

b<sub>1</sub> = (a, b, c, g),  b<sub>2</sub> = (a, b, c, b, c, g), b<sub>3</sub> = (a, b, e, f, g), b<sub>4</sub> = (a, d, e, f, g), b<sub>5</sub> = (a, d, f, g).  
p<sub>1</sub>= (a, b, c, b, e, f, g), p<sub>2</sub>=(a, b, c, b, c, b, c, g)

![](img/Pasted_image_20261123100816.png)

#### Linear Combination of Paths

- A path *p* is a *linear combination* of paths b<sub>1</sub>, b<sub>2</sub>, …, b<sub>n</sub>, if there are integer numbers a<sub>1</sub>, a<sub>2</sub>, …, a<sub>n</sub> such that 

$$p=a_1 \times b_1 + a_2 \times b_2 + \dots a_n \times b_n$$

- Example:

$$p_1 = b_2 + b_3 - b_1, \hspace{2em} p_2= 2 \times b_2 - b_1$$

- A set of paths is said to be ***independent*** if none of them is a linear combination of the others. 
- A set B of independent paths is a ***base set***, if every path in the graph is a linear combination of the paths in the set B. 

#### Cyclomatic Complexity \[McCabe 1976\]

Given a flow graph *G*, *n* the number of nodes in *G*, *e* the number of edges.

- **Theorem**<br>In a flow graph, there are $e-n+2$ independent complete (basic) paths. This number is called the ***cyclomatic complexity*** of the flow graph. <br>Any set of $e-n+2$ independent complete paths can form a base set of the flow graph.
- **Example**<br>The flow graph FG3 has $e=10$, $n=7.$ So, it has $e-n+2 = 10-7+2 = 5$ independent complete paths. Therefore, its cyclomatic complexity is 5.

### Measuring SW Quality

- Defect-based quality measures
    - Defect-density:
        - $\text{Defect density} = \frac{\text{number of known defects}}{\text{product size}}$
    - Spoilage:
        - $\text{System spoilage} = \frac{\text{Time to fix post-release defects}}{\text{Total system development time}}$
            - <span style="color: red"><i>Used by Japanese companies</i></span>

#### Example: Defect Density Data (Grady 1987)

![](img/Pasted_image_20261123102633.png)

#### Example: Hitachi Data

![](img/Pasted_image_20261123102710.png)

The figure show quality improvement at Hitachi in 3 years.

#### Example: Data From an Italian Company

| Measure                                 | Project A | Project B | Project C |
| --------------------------------------- | --------- | --------- | --------- |
| Estimated effort (person hours)         | 330       | 1488      | 2920      |
| Actual effort (person hours)            | 350       | 1452      | 2920      |
| Work (new developed NCSS)               | 4642      | 11199     | 32254     |
| Size (Delivered NCSS)                   | 21252     | 220646    | 227049    |
| Defect density (defects/KLOC)           | **0.22**  | **1.25**  | **0.25**  |
| Testing effort  (% of the total effort) | 41        | 56        | N.A.      |
| Productivity (work/person months)       | 2122      | 1234      | 1767      |

> <span style="color: red"><i>Most software engineers consider a defect density below 2 per KLOC to be very good when a software system is delivered.</i></span>

### Test Adequacy Measurement

- **Definition**: 
    - A test adequacy measurement is a mapping *M* from testing *T* to real numbers r in the unit interval \[0,1\] such that the greater is *M*(*T*), the more adequate is the test *T*. 
- **Examples**: 
    - *Statement coverage*: percentage of statements (or more formally the nodes in the flow graph) executed during testing;
    - *Branch coverage*: percentage of branches (or more formally, the edges in the flow graph) executed during testing;
    - *Mutation score*: the percentage of non-equivalent mutants killed by testing
- **Relation to test adequacy criteria**
    - In general, every test adequacy criteria can be expressed as a test adequacy measurement.

### Reliability Metrics

- Probability of Failure on Demand (FPD)
    - Example: For one in every 1000 requests the service fails per time unit: FPD = 0.001
- Rate of Failure Occurrence (Failure Rate) (RFO) 
    - Example: Two failures for each 100 operational time units of operation: RCF = 0.02
- Mean Time to Failure (MTTF): MTTF = 1/RFO
    - Average time between observed failures (aka MTBF) 
- Availability = MTBF / (MTBF+MTTR)
    - MTBF = Mean Time Between Failure
    - MTTR = Mean Time to Repair

> *Time Units*:  
> - *Execution Time*: normally used for non-stop systems  
> - *Calendar Time*: applicable if the system has regular usage patterns  
> - *Number of Transactions*: applicable for demand type transaction systems

### Types of Failures

- Transient - only occurs with certain inputs
- Permanent - occurs on all inputs
- Recoverable - system can recover without operator help
- Unrecoverable - operator has to help
- Non-corrupting - failure does not corrupt system state or data
- Corrupting - system state or data are altered

| Failure Type                | Example                                                     | Metric                                  |
| --------------------------- | ----------------------------------------------------------- | --------------------------------------- |
| Permanent<br>Non-corrupting | ATM fails to operate with any card, must restart to correct | RFO = .0001<br>Time unit = days         |
| Transient<br>Non-corrupting | Magnetic stripe can't be read on undamaged card             | FPD = .0001<br>Time unit = transactions |

## Further Readings

- Roger S. Pressman, *Software engineering: a practitioner's approach*, 8th Edition, McGraw-Hill Education, 2015. 
    - *Chapter 21: Software quality assurance*, 
    - *Chapter 30: Product metric*.  
- Gordon Schulmeyer, Handbook of Software Quality Assurance, 4<sup>th</sup> Edition, Artech House, 2008 (*Available online as eBook*)<br>*(Chapter 3: standards, Chapter 16: metrics)*
- BSI, *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models*, ISO/IEC 25010 Standard (*Available on Moodle*)
- Norman Fenton and Shari Pfleeger, *Software Metrics- A Rigorous & Practical Approach*,  2<sup>nd</sup> Edition, 1997. 
- Alan Gillies, Software Quality: Theory and Management, Second Edition, International Thomson Computer Press, 1997. 

Source:
<a href="/obu/level6/software-engineering/week8/CHC6173-Lecture%208%20-%20Software%20Quality%20Models%20and%20Metrics.ppt" class="office-preview">
  CHC6173-Lecture 8 - Software Quality Models and Metrics.ppt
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
