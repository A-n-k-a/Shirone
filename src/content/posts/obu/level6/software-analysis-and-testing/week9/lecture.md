---
title: "Lecture 9: Logic-Based Program Analysis and Testing"
published: 2026-12-01
publishedAt: 2026-12-01T14:30:00+08:00
description: "The theory of software testing, Technical skills of software testing."
image: "./128100493.jpg"
tags: ["Software Testing"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## This Week’s Learning Outcomes

- The theory of software testing:
    - Principles of <span style="color: red">symbolic execution</span> and its uses in software analysis and testing
    - <span style="color: red">Testing predicates</span> and <span style="color: red">predicate coverage criteria</span>
- Technical skills of software testing
    - Use of symbolic execution technique to generate test cases (by working out path conditions)
    - Use of symbolic execution to work out the function computed by a path, thus to prove program correctness
    - Uses of predicate coverage criteria in program test

## Example: DISCOUNT INVOICE

A company produces two goods, X and Y, with prices £5 for each X purchased and £10 for each Y purchased. An order consists of a request for a certain number of X's and a certain number of Y's.

The cost of the purchase is the sum of the costs of the individual demands for the two products discounted as explained below.

- If the total is greater than £200 a discount of 5% is given,
- If the total is greater than £1000 a discount of 20% is given.

Also the company wishes to encourage sales of X and give a further discount of 10% of the total cost, if more than thirty X's are ordered.

Non-integer final costs are rounded down to give an integer value.

### Partitioning Input Space

Partitioning Input space According to Implementation Program

```
DISCOUNT_INVOICE(x, y: Int)
    var discount1, discount2: int;
    input (x, y);
    if x <= 30
        then discount2 := 100
        else discount2 := 90
    endif;
    sum := 5 * x + 10 * y;
    if sum <= 200
        then discount1 := 100
        elseif sum <= 1000
        then discount1 := 95
        else discount1 := 80
    endif;
    output(round (sum * discount1 * discount2, 10000))
end
```

### Flow Graph of the Program

![](img/Pasted_image_20261130165124.png)

### Paths and Path Conditions

| Path                       | Path Condition                      |
| -------------------------- | ----------------------------------- |
| (b, a1, a2, a4, a5, a8, e) | x ≤ 30, (5\*x + 10\*y) ≤ 200        |
| (b, a1, a2, a4, a6, a8, e) | x ≤ 30, 200 < (5\*x + 10\*y) ≤ 1000 |
| (b, a1, a2, a4, a7, a8, e) | x ≤ 30, 1000 < (5\*x + 10\*y)       |
| (b, a1, a3, a4, a5, a8, e) | 30<x, (5\*x + 10\*y) ≤ 200          |
| (b, a1, a3, a4, a6, a8, e) | 30<x, 200 < (5\*x + 10\*y) ≤ 1000   |
| (b, a1, a3, a4, a7, a8, e) | 30<x, 1000 < (5\*x + 10\*y)         |

### Sub-Domains

![](img/Pasted_image_20261130165324.png)

### Demonstration: Discount Invoice

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <thead>
    <tr>
      <th>Location</th>
      <th>x</th>
      <th>y</th>
      <th>D1</th>
      <th>D2</th>
      <th>Sum</th>
      <th>Path Condition</th>
      <th>Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>&lt;b&gt;</td>
      <td colspan="7">Begin</td>
    </tr>
    <tr>
      <td>&lt;a1&gt;</td>
      <td>a</td>
      <td>b</td>
      <td>--</td>
      <td>--</td>
      <td>--</td>
      <td>true</td>
      <td>--</td>
    </tr>
    <tr>
      <td>&lt;a2&gt;</td>
      <td>a</td>
      <td>b</td>
      <td>100</td>
      <td>--</td>
      <td>--</td>
      <td>a &lt;= 30</td>
      <td>--</td>
    </tr>
    <tr>
      <td>&lt;a4&gt;</td>
      <td>a</td>
      <td>b</td>
      <td>100</td>
      <td>--</td>
      <td>5*a + 10*b</td>
      <td>a &lt;= 30</td>
      <td>--</td>
    </tr>
    <tr>
      <td>&lt;a5&gt;</td>
      <td>a</td>
      <td>b</td>
      <td>100</td>
      <td>100</td>
      <td>5*a + 10*b</td>
      <td>a &lt;= 30,<br>5*a+10*b &lt;= 200</td>
      <td>--</td>
    </tr>
    <tr>
      <td>&lt;a8&gt;</td>
      <td>a</td>
      <td>b</td>
      <td>100</td>
      <td>100</td>
      <td>5*a + 10*b</td>
      <td>a &lt;= 30,<br>5*a + 10*b &lt;= 200</td>
      <td>Round(<br>(5*a + 10*b)<br>*100 * 100,<br>10000)</td>
    </tr>
  </tbody>
</table>

## Basic Ideas of Symbolic Execution

- Use symbols (rather than actual values) to represent values held by program variables;
- Follow the execution of the program by tracking:
    - The values of variables are represented as expressions containing symbols (symbolic values)
    - The path condition is represented as a Boolean expression with variables in symbolic values

### Symbolic Execution Rules (1)

- Initialization Rule: (at beginning)
    - Path condition = <span style="color: #000090"><b><i>true</b></i></span>;
    - All variables = <span style="color: #000090"><b><i>undefined</b></i></span>;
- Input Rule: (e.g.: *input*(x))
    - Give a new symbol to the symbolic value of variable x. 
- Constant Rule: (e.g.: 3.14156, nil, etc.)
    - The symbolic value of a literal constant is the literal. 
- Assignment Rule: (e.g.:  *x* := *exp*);
    - Evaluate the symbolic value of *exp*, 
    - Replace the symbolic value of variable *x* by symbolic value of *exp* as obtained in the above
- Control Transfer Rule: (e.g.: condition *ConExp*)
    - Evaluate the symbolic value of the control transfer condition *ConExp*
    - Add the symbolic value of *ConExp* to the path condition 

### Symbolic Execution Rules (2)

- Procedure/Function Call Rule:

```
Declaration:  
	Procedure func(var int: x, y): int; 
	Begin 
		body_statement; 
		return (exp); 
	End
Call: func(e1, e2)
```

- Evaluate the symbolic value of expressions e1 and e2;
- Use the symbolic values of e1 and e2 as the initial values of x and y for the symbolic execution of the body_statement (<span style="color: red"><i>assume a path is executed in the body and the path is feasible</i></span>); 
- Evaluate the symbolic value of *exp* as the result value;
- The result value replaces the value of *func(e1, e2)*.

## Uses of Symbolic Executions

- Check the Feasibility of a Path
    - ***Definition***: A path in a program is feasible is there is a set of values for the input variables on which the program path will be executed. 
    - ***Implication***: A path is feasible if and only if the path condition is not False (i.e. it is <span style="color: #000090"><b><i>satisfiable</b></i></span>). 
- Generation of test data
    - Solve the condition for a path condition, one can generate a test data for the test case represented by the path
- Verify the correctness of the program on a path
    - Prove the output symbolic value of the program on a path is what the specification on the subdomain represented by the path condition 

### Example: Generate Test Data and Check Path Feasibility

- Consider the Discount Invoice example
    - The path condition for P1:
    - a <= 30,  5\*a + 10\*b <= 200 
    - The inequality has solutions, for example:
        - a=25, b=5
        - a=20, b=10
        - a=10, b=10
    - ***Conclusion***: the path is feasible. 
    - ***Note***: these points are test data in the area A

![](img/Pasted_image_20261130170616.png)

## Predicate Coverage

Consider the following Java code for classification of triangles:

```java
public enum TriangleType {
	equilaterial, isoscelene, scalene, noneTriangle};
class Triangle {
	public double x, y, z =0;
	public TriangleType triangleType;
	public void Classify() {
		if (x <= 0.0 || y <= 0.0 || z <= 0.0 || x+y <=z || x+z <= y || y+z <= x) {
			triangleType = TriangleType.noneTriangle}
		else { if (x==y && y==z) {
				triangleType = TriangleType.equilaterial; }
			else {if (x==y || y==z || x==z) {
					triangleType = TriangleType.isoscelene; }
				else triangleType = TriangleType.scalene;};};
	}
};
```

---

- The following set of test cases achieves branch coverage:
    - Test case 1: x<=0  ==> not a triangle
        - Test data: <-1, 2, 2> 
    - Test case 2: x=y=z ==> equilateral 
        - Test data: <2, 2, 2>
    - Test case 3: x=y ==> isoscelene
        - Test data: <2, 2, 3>
    - Test case 4: x!=y, y!=z, x!=y ==> scalene 
        - Test data <2, 3, 4>
- It does not test whether the program correctly deals with many situations. For example: 
    - What if y <=0? z<0? 
    - What if the sum of two sides is shorter than the third side? 
- Any other control flow coverage criteria or data flow coverage criteria does not help! It satisfies the all path coverage criterion. 

![](img/Pasted_image_20261130170905.png)

## Predicates and Boolean Expressions

- Predicates
    - Formulas or expressions that evaluates to a logic value: True or False
- Uses
    - In program:
        - Represented in program code as Boolean expressions 
        - Used as conditions of control transfers, such as
            - `if (x==y && x!=z) then TriangleType := “Isoscelene” end`
    - In requirements specification:
        - In functional requirements:<br>If the number x of the product ordered is greater than or equal to 30, give 10% off the total price. 
            - (x≥30) => (price = 90% × sum)
        - In UML models
            - In state chart as condition for state transition

## Structure of Predicates

- Atomic clauses:
    - Boolean variables: 
        - Variables declared as Boolean type, e.g.  `p, q`, `var p, q : Bool;`
        - Elements in a structured data (e.g. Fields and Array elements) of Boolean type, e.g. `Switches[i]`, `Roadmap.IsEnd`
    - Relational expressions: 
        - Expressions of Boolean type formed by a relational operator on numerical or string type expressions, e.g. `x<30`, `5 * x + 10 * y <= 200`
    - Function calls that returns a Boolean value: e.g. `IsWeekend(Sunday)`
- Formulas formed from using logic operators: 
    - &&: and     	        `(x<=30) && (5*x +10*y<=200)`
    - || : or			`(x<=0) || (y<=0) || (z<=0)`
    - ~: not			`~(x+y<z)`
    - =>: imply 		`(x+y<z) => (Type==NonTriangle)`
    - ≅: Equivalent 	         `(Today==Thursday) ≅ (Tomorrow==Friday)`
- Formulas formed from predicates using quantifiers (<span style="color: red"><i>Not common in programming languages</i></span>)
    - $\forall x.P(x)$: For all x such that P(x) is true; 
    - $\exists x.P(x)$: Exists x such that P(x) is true.  

## Logic Clauses

A clause is a predicate with no logical operators

$$
((a \textcolor{red}< b) \textcolor{red}\land C) \textcolor{red}\lor ((a \textcolor{red}\ge b) \textcolor{red}\land p(x))
$$
$$
\textcolor{blue}{P} \textcolor{blue}{=} \textcolor{blue}{(a < b)} \textcolor{red}{\lor} \textcolor{blue}{f(z)} \textcolor{red}{\land} \textcolor{blue}{D} \textcolor{red}{\land} \textcolor{blue}{(m \ge n \times o)} \\
- \textcolor{blue}P\text{ is a predicate}
$$

How many clauses for P?

<span style="color: rgb(40,160,255)">P</span> has four <span style="color: rgb(40,160,255)">clauses</span>:

1. $\textcolor{blue}{(a < b)}$ - relational expression
2. $\textcolor{blue}{f(z)}$ - boolean-valued function
3. $\textcolor{blue}{D}$ - boolean variable
4. $\textcolor{blue}{(m \ge n \times o)}$ - relational expression

::: collapse accordion
- How many clauses for bellowing code?

  9
:::

```java
public enum TriangleType {
    equilateral, isoscelene, scalene, noneTriangle
}

class Triangle {
    public double x, y, z = 0;
    public TriangleType triangleType;
    public void Classify() {
        if (x <= 0.0 || y <= 0.0 || z <= 0.0 || x + y <= z || x + z <= y || y + z <= x) {
            triangleType = TriangleType.noneTriangle;
        } else {
            if (x == y && y == z) {
                triangleType = TriangleType.equilateral;
            } else {
                if (x == y || y == z || x == z) {
                    triangleType = TriangleType.isoscelene;
                } else {
                    triangleType = TriangleType.scalene;
                }
            }
        }
    }
}
```

## Predicate Coverage Criteria

- Decision Coverage
    - ***Definition***. A test suite *T* satisfies the decision coverage criterion, if for each feasible predicate *P* in the program, there is one evaluation of the clause *C* during the test executions on *T* that *C*’s value is *True*, and one evaluation of *C* that *P*’s value is *False*. 
    - Decision coverage is equivalent to branch coverage, if every branching is controlled by a predicate. 

### Example: Decision Coverage

```java {9}
public enum Season { Spring, Summer, Autumn, Winter }
public enum Weather { Raining, Fine, Cloudy, Snowing }
public class LeisureAdvisor {
	Season season;
	Weather weather;
	Double time;
	String suggestion;
	public void Advise() {
		if ((season == Season.Winter && !(weather == Weather.Raining)) 
			|| ((season == Season.Summer) && (time <= 10.00))) 
		{ suggestion = "play football"; }
		else suggestion = "play game";
	}
}
```

<span style="color: blue">Two test cases below are adequate to meet decision coverage criterion:</span>

- <span style="color: blue">&lt;season=Summer, weather=Fine, time=9:30&gt;</span>
- <span style="color: blue">&lt;season=Summer, weather=Fine, time=10:30&gt;</span>

---

- Clause Coverage
    - ***Definition***. A test suite *T* satisfies the clause coverage criterion, if for every feasible clause *C* in every predicate *P* in the program, there is one evaluation of the predicate *P* during the test executions on *T* that *P*’s value is True, and one evaluation of *P* that *P*’s value is *False*. 
    - Clause coverage does <span style="color: red">not</span> subsume predicate coverage (=branch coverage)! 

#### Example 1: Clause Coverage

$$
\textcolor{blue}{P} \textcolor{blue}{=} \textcolor{blue}{(a < b)} \textcolor{red}{\lor} \textcolor{blue}{f(z)} \textcolor{red}{\land} \textcolor{blue}{D} \textcolor{red}{\land} \textcolor{blue}{(m \ge n \times o)} \\
- \textcolor{blue}P\text{ is a predicate}
$$

![](img/Pasted_image_20261130173934.png)

#### Example 2: Clause Coverage

```java {9}
public enum Season { Spring, Summer, Autumn, Winter }
public enum Weather { Raining, Fine, Cloudy, Snowing }
public class LeisureAdvisor {
	Season season;
	Weather weather;
	Double time;
	String suggestion;
	public void Advise() {
		if ((season == Season.Winter && !(weather == Weather.Raining)) 
			|| ((season == Season.Summer) && (time <= 10.00))) 
		{ suggestion = "play football"; }
		else suggestion = "play game";
	}
}
```

<span style="color: blue">Two test cases below are adequate to meet decision coverage criterion:</span>

- <span style="color: blue">&lt;season=Summer, weather=Fine, time=9:30&gt;</span>
- <span style="color: blue">&lt;season=Summer, weather=Fine, time=10:30&gt;</span>

<span style="color: blue">On both test cases, the program goes to the “<i>play game</i>” branch!</span>

## Clause Combination Coverage

**Definition**.  
A test suite *T* satisfies the clause combination coverage criterion, if for every predicate *P* in the program, and every feasible combination of the clauses’ values in *P*, there is one evaluation of the predicate *P* during the test executions on *T* such that clauses’ values are the same as in the combination. 

### Example: Clause Combination Coverage

![](img/Pasted_image_20261130174402.png)

> 注意：`season == Season.Winter` 和 `season == Season.Summer` 不可能同时为 True

## Summary (1)

- Symbolic execution:
    - Principle: 
        - It uses symbols to represent values to interpret the execution of program<br><span style="color: blue">It is a software analysis technique.</span>
    - Applications: 
        - To analyze path condition
        - To analyze the function computed by a path
        - To prove program correctness
    - Implementation techniques:
        - Interpretation of program code according to symbolic evaluation rules
        - Symbolic extension of virtual machine

## Summary (2)

- Logic-based testing
    - Predicates:<br><span style="color: #000090">There are more predicate coverage criteria proposed and studied in the literature, and required by standards.</span>
        - Logic formulas in specification, models, etc.
        - Boolean expressions in program
    - Adequacy criteria:<br><span style="color: #000090">These criteria are defined for testing Boolean expressions in program, but they can be easily adapted for specification-based testing.</span>
        - Decision coverage
        - Clause coverage
        - Clause combination coverage
    - Subsumption relations
        - Clause combination coverage subsumes decision coverage and clause coverage

Source: [chc6072-lecture9.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fchc6072-lecture9_3.pptx&wdOrigin=BROWSELINK)
