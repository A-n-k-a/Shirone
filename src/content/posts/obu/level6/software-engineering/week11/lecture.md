---
title: "Consolidation"
published: 2026-12-14
publishedAt: 2026-12-14T08:10:00+08:00
description: "Task 4"
image: "./116767835.png"
tags: ["Consolidation"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

## Task 4(A)

- Unit test plan 
    - All classes of objects of your component for task 3(A) 
    - Develop a unit test plan for these classes
        - <span style="color: red">All classes from your chosen component from component diagram</span>
- Marking: 
    - 15 Marks
    - Individual work
- Expected quality. Your test plan should be 
    - consistent with both class diagram <span style="color: red">and component diagram</span>
    - cover all **methods** and **attributes** of the unit 
    - sufficiently detailed so that it can be executed by the testers

<span style="color: red">component diagram: <i>Operation conditions are typically documented in the document about the function implemented by a method of the class or the operation of the provided interface.</i></span>

![](img/Pasted_image_20261214082521.png)

### Example: Mobile Restaurant Booking

<span style="color: #00266A">To test the microservice <b>Registration manager</b>, we design test cases for all its classes, All methods from User and Customer classes should be included in the test.</span>

![](img/Pasted_image_20261214082931.png)

---

<span style="color: #00266A">Class to test: User</span>

| Test Case                 | Method and Parameters                                   | Expected output |
| ------------------------- | ------------------------------------------------------- | --------------- |
| Registration successfully | userRequestRegisterAccount("012501", "Aymen", “123456") | Customer id     |
| Registration failed       | userRequestRegisterAccount("012501", "Aymen", "123456") | Error message   |
| Incorrect credentials     | userRequestLogin("Aymen","123457", "161.73.149.221")    | Error message   |
| Correct credentials       | userRequestLogin("Aymen","123456", "161.73.149.221")    | Access code     |

- And so on in order to cover all methods with test data in the test plan (*without forgetting the need to do the same thing* for the class **Customer**).

## Task 4(B)

- System test plan 
    - Select one use case of your subsystem, <span style="color: red">Same from Task 1(B)</span>
    - Develop a system test plan to test the application on the selected use case
    - Cover all different scenarios of the use case 
- Marking
    - 15 Marks
    - Individual work
- Expected quality. The test plan should be: 
    - consistent with the requirements definition and the models of task 1
    - cover all possible scenarios [+scenarios] of using the subsystem in the use case 
    - cover all possible internal behaviours [+behaviours] of the system as modelled and designed
    - sufficiently detailed so that is can be executed by testers

[+scenarios]: Consistent to the activity diagram

[+behaviours]: Consistent to the sequence diagram

### How to do Task 4(B)

- There are a number different way
    - Use case driven approach
        - Identify use cases and its scenarios
        - Build a use case model
        - Build an activity model for the use cases
        - **Derive test cases from scenario descriptions**
- Activity analysis approach
    - Model how user should interact with the system in activity diagrams
    - Identify scenarios and use cases
    - Build use cases model
    - **Derive test cases from scenario descriptions**

<span style="color: red"><i>Both Use case driven approach and Activity analysis approach need scenario descriptions</i></span>

<span style="color: red"><i>How to derive test cases and test data from scenario descriptions is covered in Lecture 9.</i></span>

![](img/Pasted_image_20261214083758.png)

### Example: Mobile Restaurant Booking

![](img/Pasted_image_20261214084053.png)

### Derive Scenarios From Activity Diagram

![](img/Pasted_image_20261214084552.png)

- <span style="color: red">There are many possible paths in an activity diagram</span>
- <span style="color: red">Each path makes a scenario</span>
- <span style="color: red">Each scenario makes a test case</span>

### Description of Scenario

Use Case: Search for a restaurant  
Scenario: Successful search without customer info on device

| Customer                                                            | System                                                                            |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1. Enter search criteria                                            |                                                                                   |
| 2. Get customer info on device (failed)                             |                                                                                   |
| 3. Get location                                                     |                                                                                   |
| 4. Enter customer info                                              |                                                                                   |
| 5. Submit search request (customer info, search criteria, location) | 6. Retrieve restaurant info with customer info, search criteria and location data |
| 8. View list of restaurant                                          | 7. Generate a list of restaurants                                                 |
| 9. Select one restaurant from the list                              |                                                                                   |
| 10. Send request of restaurant details to the system                | 11. Retrieve restaurant details                                                   |
| 12. View restaurant detail                                          |                                                                                   |
| 13. Proceed to book a table                                         |                                                                                   |

### Derive Test Case from Scenarios

- Test Data
    - Input:
        - Search criteria: type of restaurant, distance from location, price range
        - Location: Postcode
        - Customer info: name
        - Selected restaurant for viewing details
    - Stored data:
        - On mobile devise:
            - Customer info: no data stored
        - On Cloud:
            - List of restaurant that satisfies the search criteria (not empty)
            - Details of the selected restaurant (not empty)
    - Output:
        - List of Restaurant
        - Details of Restaurant

<span style="color: red">A Test case should consists of two parts:</span>

- <span style="color: red">Test Data: The data for performing test</span>
- <span style="color: red">Test Process: The sequence of  test actions to perform by the tester</span>

![](img/Pasted_image_20261214085200.png)

- Test Process
    1. Set up test context
        - a. Mobile device: not to contain customer info; 
        - b. Restaurant database: (a) to contain restaurants that meet search criteria; (b) to contain details of restaurant to be selected
    2. Input search criteria 
    3. Get customer info 
        - a. Expected output: ”No customer info”. 
        - b. Check: if output match the expected
    4. Input location
    5. Input customer info
    6. Submit search request 
        - a. Expected output: A list of restaurant that meet search criteria
        - b. Check: (a) if restaurants meet search criteria; (b) if restaurant missing from the list
    7. Select one restaurant from the list
        - a. Expected output: Details of the selected restaurant
        - b. Check: If details of the restaurant is correct and complete
    8. Proceed to booking
        - a. Expected output: Booking interface to display

Source:
<a href="/obu/level6/software-engineering/week11/CHC6173-2022-Lecture%2011-%20Tutorial%20-%20Test%20Case%20Design.pptx" class="office-preview">
  CHC6173-2022-Lecture 11- Tutorial - Test Case Design.pptx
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
