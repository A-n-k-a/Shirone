---
title: "Week 8 Exercise: Software Quality Models and Metrics"
published: 2026-11-24
publishedAt: 2026-11-24T09:45:00+08:00
description: "TThe practical questions are intended to give an exercise on the software quality models and metrics."
image: "./149478541.png"
tags: ["Practical", "Software Architecture", "Software Quality Models", "Software Metrics"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

## Introduction

The practical questions are intended to give an exercise on the software quality models and metrics.

## Work at the practical class

1. The following is a flow graph. Calculate its cyclomatic complexity.

![](img/Pasted_image_20261123161030.png)

> [!TIP]
> Reference Answer: $e-n+2=15-13+2=4$

2. Draw a flow graph for the following Java program and calculate it cyclomatic complexity.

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

## Work After the class

Search for information from reliable sources (such as ISO/IEC standards) to give a definition to each of the following software quality attributes:

- Correctness
- Reliability 
- Testability 
- Reusability 
- Efficiency 
- Usability 
- Portability 
- Modifiability 
- Maintainability  
- Security 
- Scalability

## Case Study

1. Consider the Mobile Restaurant Booking System. For each software quality attribute in your chosen quality model, answer the following questions. 
    1. Give some examples of quality requirements of the system on the quality attribute.
    2. Discuss whether the quality attribute can be measured quantitively. If yes, specify the quality requirements in a testable and verifiable way by stating the metrics to be used and target value to be achieved.   
2. Assume that you are a quality engineering for the project of developing the system, conduct the following quality management planning activities:
    1. List the types of documents to be produced by the project.
    2. Define the document format so that the documents produced in the project will be consistent in the format.
    3. Define the quality assurance techniques to be applied on these software artifacts.
    4. Define audit activities to be applied the quality assurance activities applied to the documents.
    5. Define the process of quality assurance for these software artifacts, i.e. define who is doing what and the workflow.
    6. Define the configuration management process (including change management).
    7. Decide on which configuration platform will be used. 

Source:
<a href="/obu/level6/software-engineering/week8/CHC6173-Practical%208%20-%20Software%20Quality%20Models%20and%20Metrics.docx" class="office-preview">
  CHC6173-Practical 8 - Software Quality Models and Metrics.docx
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
