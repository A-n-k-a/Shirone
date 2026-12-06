---
title: "Practical 9: Symbolic Execution and Predicate Testing"
published: 2026-12-03
publishedAt: 2026-12-03T11:05:00+08:00
description: "Consider the following Java program for classifying triangles."
image: "./144607764.png"
tags: ["Decisions", "Clauses"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

**Question 1.** Consider the following Java program for classifying triangles.

```java
public enum TriangleType {
    equilateral, isoscelene, scalene, noneTriangle
};

class Triangle {
    public double x, y, z = 0;
    public TriangleType triangleType;
    
    public void Classify() {
    };
}

public class Triangle1 extends Triangle {
    public void Classify() {
        if (x <= 0.0 || y <= 0.0 || z <= 0.0
                || x + y <= z || x + z <= y || y + z <= x)
            triangleType = TriangleType.noneTriangle;
        else if (x == y && y == z) {
            triangleType = TriangleType.equilateral;
        } else {
            if (x == y || y == z || x == z) {
                triangleType = TriangleType.isoscelene;
            } else
                triangleType = TriangleType.scalene;
        }
    }
}
```

(1) For Triangle1, please use symbolic execution manually to find the condition on input values so that the Classify method will assign the enumeration value equilaterial, scalene and noneTriangle to variable triangle type respectively  
(2) For the subclasses Triangle1, design a test suite for testing the classify method to meet the adequacy criteria decision coverage  

Reference Answer:  
Decision Coverage:  
Decisions:  
① `x <= 0.0 || y <= 0.0 || z <= 0.0 || x + y <= z || x + z <= y || y + z <= x`  
② `x == y && y == z`  
③ `x == y || y == z || x == z`  

|               | ①   | ②   | ③   |
| ------------- | --- | --- | --- |
| x=0, y=0, z=0 | T   |     |     |
| x=1, y=1, z=1 | F   | T   |     |
| x=2, y=2, z=1 | F   | F   | T   |
| x=2, y=3, z=4 | F   | F   | F   |

要点：列出 Decision ，让每一个 Decision 都至少有一个 T 和一个 F，在此题中，由于前置 Decision 为 T 时，无法执行后续 Decision ，在表格中需要留空

Clause Coverage:  
Clause:  
① `x <= 0.0`  
② `y <= 0.0`  
③ `z <= 0.0`  
④ `x + y <= z`  
⑤ `x + z <= y`  
⑥ `y + z <= x`  
⑦ `x == y`  
⑧ `y == z`  
⑨ `x == z`

|               | ①   | ②   | ③   | ④   | ⑤   | ⑥   | ⑦   | ⑧   | ⑨   |
| ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| x=0, y=0, z=0 | T   | T   | T   | T   | T   | T   |     |     |     |
| x=1, y=1, z=1 | F   | F   | F   | F   | F   | F   | T   | T   |     |
| x=2, y=3, z=2 | F   | F   | F   | F   | F   | F   | F   | F   | T   |
| x=2, y=3, z=4 | F   | F   | F   | F   | F   | F   | F   | F   | F   |

同 Decision ，无法执行的部分应留空

Source: [exercise-week-9-symbolic-execution-and-predicate-testing.pdf](https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/exercise-week-9-symbolic-execution-and-predicate-testing_0.pdf)
