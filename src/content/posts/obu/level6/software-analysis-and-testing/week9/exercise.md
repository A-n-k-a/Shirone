---
title: "Exercise 9"
published: 2026-12-03
publishedAt: 2026-12-03T11:15:00+08:00
description: "Decisions and Clauses"
image: "./55980759.jpg"
tags: ["Decisions", "Clauses"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

```java
public enum Day {Weekday, Weekend}
public enum Traffic {Heavy, Moderate, Light}
public class TravelAdvisor {
    Day day;
    Traffic traffic;
    double distance;
    String suggestion;
    public void advise() {
        if ( (day == Day.Weekend && !(traffic == Traffic.Heavy)) 
             || (distance <= 5.0 && traffic == Traffic.Light) ) 
        {
            suggestion = "Take a bike";
        } else {
            suggestion = "Take a bus";
        }
    }
}
```

Clauses (simple predicates, no logical operators):

1. **C1:** `day == Day.Weekend`
2. **C2:** `traffic == Traffic.Heavy`
3. **C3:** `distance <= 5.0`
4. **C4:** `traffic == Traffic.Light`

|**Test**|**day**|**traffic**|**distance**|**C1**|**C2**|**C3**|**C4**|
|---|---|---|---|---|---|---|---|
|TC1|Weekend|Moderate|6.0|T|F|F|F|
|TC2|Weekday|Heavy|6.0|F|T|F|F|
|TC3|Weekday|Light|4.0|F|F|T|T|

Decision Coverage

The **entire if condition** evaluates **True and False** at least once, **clauses may not all switch**.

|**Test**|**day**|**traffic**|**distance**|**Decision**|**Suggestion**|
|---|---|---|---|---|---|
|TC1|Weekend|Moderate|6.0|True|Take a bike|
|TC2|Weekday|Heavy|6.0|False|Take a bus|

Source: [exercise.docx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fexercise_15.docx&wdOrigin=BROWSELINK)
