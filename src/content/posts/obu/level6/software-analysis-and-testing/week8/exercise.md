---
title: "Exercise 8"
published: 2026-11-26
publishedAt: 2026-11-26T11:15:00+08:00
description: "SumArray"
image: "./152130644.jpg"
tags: ["JUnit"]
category: "Software Analysis and Testing"
draft: false
pinned: false
lang: en
---

Consider the following Java class:

```java
import java.util.Random;
public class ArrayOperations {
    public int SumArray(int[] numbers) {
        int sum = 0;
        for (int i = 0; i < numbers.length; i++) {
            sum = sum + numbers[i];
        }
        return sum;
    }
}
```

We want to test the `SumArray()` method using **Random-based Metamorphic Testing**.

We use the following random test data generation strategy:

- Generate a random integer array with a length between 1 and 10.
- Each array element is a random integer between -10 and 10.
- Generate a random integer k between 1 and 10.

The **metamorphic relation (MR)** is:

- Add k to the end of the original array.
- The new array's sum should increase by exactly k.

Formally:

`SumArray(A+[k])=SumArray(A)+k`

The following is the pseudocode of the test case:

1. Generate a random array `seedArray`.
2. Generate a random integer `k`.
3. Create `mutantArray` by appending `k` to `seedArray`.
4. Calculate `seedResult` and `mutantResult`.
5. Check whether `mutantResult == seedResult + k`.

**Please write the corresponding Java test code in the** `test()` **method.**

```java
public void test() {
    Random random = new Random();
    int[] seedArray = new int[random.nextInt(1, 10) + 1];
    for (int i = 0; i < seedArray.length - 1; i++) {
        seedArray[i] = random.nextInt(-10, 10);
    }
    ArrayOperations arrayOperations = new ArrayOperations();
    int seedResult = arrayOperations.SumArray(seedArray);
    int k = random.nextInt(-10, 10);
    seedArray[seedArray.length - 1] = k;
    int mutantResult = arrayOperations.SumArray(seedArray);
    assertEquals(mutantResult, seedResult + k);
}
```

Source: [exericse.docx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fexericse.docx&wdOrigin=BROWSELINK)
