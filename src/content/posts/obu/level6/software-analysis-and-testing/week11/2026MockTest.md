---
title: "CHC6072 Software Analysis and Testing"
published: 2026-12-08
publishedAt: 2026-12-08T16:05:00+08:00
description: "2026 Mock Test"
image: "./152412151.jpg"
tags: ["Mock Test"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

## Examination Rubric 

Examination length: **2 hours**.  
Answer any 3 questions.  
All questions carry equal marks.  

---

## Instructions

- Write your information on the cover page of the answer booklet.
- Write your name and student ID on the cover page of the examination paper.
- Write your name and student ID correctly on top of each page of the answer booklet where you have written your answers.

## Examination Rules

- Place you student ID card on your desk.
- It is prohibited to take electronic devices, mobile phones, books, bags and pieces of paper into the examination room. Keep your belongings in front of the classroom.
- Do not turn over the exam paper until you are told to do so.
- No discussion or talking is allowed during the examination.
- Examination malpractice is prohibited, therefore, do not copy from your friends and do not allow your friends to copy from you.
- Do not leave the examination room until you are permitted by the invigilator.
- Stop writing immediately the time limit elapse.
- Leave the exam room only after the invigilator has collected your answer booklet and granted you the permission.

## Questions

1.

a. Define the notion of **test adequacy criteria**. (3 Marks)

b. Define the notion of **subsumption relationship** between test adequacy criteria and give an example. (6 Marks)


c. Define the notion of software process models and give two examples. (6 Marks)


d. Describe the basic idea and general principle of structural software testing. (5 Marks)

e. Describe the whole process of Process of Data Mutation Testing

2.

a. Give a definition of the Cyclomatic Complexity of a program. (3 Marks)

b. Give a formula for calculating the Cyclomatic Complexity of a program if the flow graph model of the program is given.  (6 Marks)

![](img/Pasted_image_20261210161708.png)

c. Write the advantages and disadvantages of waterfall model. (5 Marks)

d. Draw a flow graph model for the following piece of Java program code. (7 Marks)

```java
public void Classify();
public class test {
    public static void fun(){
	    Input(x,y,z);
        if (x>y) {
            int a;
            a = x;
            if (z>a) {
                a = z;
                System.out.println(a);
            }
            else {
                System.out.println(a);
            }
        }
        else {
            int a;
            a = y;
            if (z>a) {
                a = z;
                System.out.println(a);
            }
            else {
                System.out.println(a);
            }
        }
    }
}
```

e. According the above graph, find a set of test paths for branch coverage criterion (4 marks)

3.

a. In the software measurement, what is measurement?  (3 makrs)

b. For each graph,a is the entry node and f is exit node.Judge whether the following statements are true. Mark True for correct ones and False for incorrect ones. (4 marks)

![](img/Pasted_image_20261210162507.png)

(a): There is neither a simple path nor an elementary path which covers node d  
(b): The simple path (a, b, c, b, d) executes the loop body once.  
(c): There is no elementary paths which can cover the edge (d, b).  
(d): The simple path (a, b, c, d, b, d, e, b, f) can be considered as exercising the loop body twice.  

c.	Consider the following original program. The input x is an integer in the range −100 to 100.

```java
int calculate(int x) {
    if (x > 10)
        return x + 1;
    else
        return x - 1;
}
```

Five mutants are generated. Each mutant contains only the single change shown below; all other code remains unchanged.

| Mutant | Change                                                      |
| ------ | ----------------------------------------------------------- |
| M1     | Replace x > 10 with x >= 10.                                |
| M2     | Replace x > 10 with x < 10.                                 |
| M3     | Replace return x + 1 with return x - 1 in the first branch. |
| M4     | Replace return x - 1 with return x + 1 in the else branch.  |
| M5     | Replace x > 10 with x >= 11.                                |

The test suite is T = {5, 15}.

1. Identify the types of mutation operators used for M1 and M3. (2 marks)
2. Give the outputs of the original program and all five mutants for each test input. (2 marks)
3. Identify the killed mutants and any equivalent mutant. (3 marks)
4. Calculate the mutation score of T. (3 marks)

d. Write a few JUnit test code to test SumOfArray method in the following code. The test code should (i) generate an array of 10 elements that each element’s value is 5, and (ii) check the correctness of the methods. (8 marks)

```java
public class Arithmetics {
	public int PowerOftwo (int N){
		if (N == 0) return 1;
		int i = 0 ;
		// count from 0 to N-1
		int powerOfTwo = 1;
		// the ith power of two
		// repeat until i equals N
		while (i < N) {
			// System.out.println(i+": "+powerOfTwo);
			// print out the power of two
			powerOfTwo = 2 * powerOfTwo;
			// double to get the next one
			i = i + 1;
		}
		return (powerOfTwo);
	}
	public int TimesOfThree (int N){
		return(3 * N);
	}
	public int SumOfArray (int[] values){
		int sum = 0 ;
		for (int i = 0; i < values.length; i++)
			sum = sum + values[i];
		return(sum);
	}
}
```

4.

a. Define a call graph and explain what its nodes and directed edges represent. (3 marks)

b.	Draw a call graph model for the following piece of Java program code. Include only the methods defined in the class. (6 marks)

```java
public class OrderService {
    
    public static void processOrder() {
        checkStock();
        calculateTotal();
    }
    
    public static void checkStock() {
        readStock();
    }
    
    public static void calculateTotal() {
        applyDiscount();
        printReceipt();
    }
    
    public static void readStock() {
    }
    
    public static void applyDiscount() {
    }
    
    public static void printReceipt() {
    }
    
}
```

c. Define the notion of test case and test data and give examples to illustrate respectively. (6 marks)

d. Give three different relationships in relational models of software quality. (6 marks)

e. What is the purpose of functional testing? (4 marks)

Source: [2026mocktest.docx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2F2026mocktest.docx&wdOrigin=BROWSELINK)
