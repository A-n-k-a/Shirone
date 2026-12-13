---
title: "Consolidation: Tutorial on Architectural Design of SaaS in Microservices Architecture"
published: 2026-12-07
publishedAt: 2026-12-07T08:10:00+08:00
description: "UML Component Diagram; Software architecture, style, and microservices; Architectural design of cloud native SaaS."
image: "./138332389.jpg"
tags: ["Consolidation", "SaaS"]
category: "Software Engineering"
draft: false
pinned: false
lang: en
---

## Outline

- UML Component Diagram
- Software architecture, style, and microservices
- Architectural design of cloud native SaaS
    - Design process
    - General design principles
- Case Study: Mobile Restaurant Booking
    - Design step by step
    - Format to specify components and connectors
- Questions and Answers

## UML Component Diagram

- What does a component diagram model 
    - How a system is decomposed into a set of components (a set of component nodes) 
    - How are these components related to each other (interfaces between components as provided and required) 
    - How each component is implemented (internal structure, and realization relation) 
- Usage
    - For component-based software development
    - Modelling software architecture

## Concepts of UML Component Diagram (A)

- Component:
    - A <u><i>self-contained</i></u> unit that encapsulates the states and behaviors of several classifiers (ie. classes in OO design)
    - A <u><i>modular part</i></u> of a system replaceable [+replaceable] by a component that offers <u><i>equivalent functionality</i></u> based on <u><i>compatibility of its interfaces</i></u>
    - Specifying the services that it provides to its clients and those that it requires from other components or services in the system in terms of its provided and required interfaces.
    - Stereo types of components:
        - Library, Executable, Document, Database, File, Process, Thread, Services, Filters, etc.

[+replaceable]: *at design time or run-time*

### Component Node (External view)

A component node depicts a component with the following information:

- The name of the component
- The provided interfaces
- The required interfaces
- The internal structure of the component (*optional*)

![](img/Pasted_image_20261207083111.png)

### Component Node: Internal Structure

The internal structure of a component can be depicted by a component diagram or a class diagram

<span style="color: blue"><b>Example:</b> A nested representation of a complex component</span>

![](img/Pasted_image_20261207083245.png)

#### Example: UML Component Diagram

<center style="color: 2271FF">UML component diagram for an online shopping system</center>

![](img/Pasted_image_20261207083418.png)

### Component Node: Alternative Notations

- External view (black-box): 
    - the interface/ports only

![](img/Pasted_image_20261207083529.png)

- Internal view (white-box): 
    - the interfaces 
    - the operations and attributes

![](img/Pasted_image_20261207083555.png)

## Concepts of UML Component Diagram (B)

- Interfaces: 
    - ***Provided interface:***
        - The interface defined by the component
    - ***Required Interface:***
        - The interface used by the component
    - Usage: They allow for the specification of 
        - ***Structural features:*** Attributes (and association ends)
        - ***Behavioral features:*** Operations/methods (and events) 
    - Implementation: a provided interface may be implemented 
        - By the component directly, or 
        - By its realizing classifiers indirectly (i.e. classes in the component) 

### Interfaces: The Lollipop Notation

**Example:** A component with interfaces represented in the form of lollipops

![](img/Pasted_image_20261207083954.png)

### Interfaces: Dependence Relation Notation

The provided and required interfaces of a component can also be represented explicitly using the dependence relations to classifiers

![](img/Pasted_image_20261207084038.png)

## Concepts of UML Component Diagram (C)

- Ports: 
    - The named sets of provided and required interfaces 
    - Typically (but not always) addressed at run-time
- Usage: 
    - connect external interfaces to internal elements

![](img/Pasted_image_20261207084145.png)

## Composition of Components

- A system (or subsystem, i.e. a component of a system) may be assembled from other components.
    - Components as parts in an encompassing component or subsystem,
    - Assembly of components together via wiring together their required and provided interfaces.

## Wiring Components Together

<span style="color: blue"><b>Example</b>: A composite structure of components with connector <b>wiring</b> between provided and required interfaces of parts</span>

![](img/Pasted_image_20261207084629.png)

## Components as Parts of A Component

<span style="color: blue"><b>Example:</b> The internal structure of a component that contains other components <b>as parts</b> of its internal assembly</span>

![](img/Pasted_image_20261207085032.png)

## Software Architecture

Software architecture is a model of a software system about its structure at the highest level of abstraction to chieve SW engineering purposes.

- Architecture is abstract
    - Software architecture is an representation of a complicated software system at the highest level of abstraction
- Architecture is about structure
    - Software architecture represents a software system in terms of the components together with the interactions among them
    - The details of the components and connectors are hidden and replaced with abstract computational entities that are characterised by a set of properties or architectural models at lower level
- Architecture is purposeful 
    - Software architecture is a model built to achieve certain software engineering purposes
    - There are different architectural models that view the system from different viewpoints according to their specific purpose

## Basic Concepts of SW Architecture

- *Components* 
    - A component is a unit of software that performs some function at run-time. 
    - *Examples*: 
        - Programs, objects, processes, clients, servers, databases, ***services***
- *Connectors*
    - A connector is a mechanism that mediates communication, coordination, or cooperation among components. 
    - Connectors describe the interactions among components. 
    - Implementations of connectors are usually distributed over many system components; often do not correspond to discrete elements of the running systems. 
    - *Examples*: 
        - Shared variable access, procedure calls, remote procedure calls, communication protocols, data streams, transaction streams, ***service requests and responses***

## Software Architectural Styles

- An architectural style defines a family of systems that have certain common architectural features.
    - Types of components
    - Types of connectors
    - Configuration patterns
    - Mechanisms of dynamic execution
- The common architectural features entail their common quality attributes

## A Catalogue of SA Styles

```mermaid
graph LR
    A[Architectural styles] --> B[Independent components]
    A --> C[Data flow]
    A --> D[Data-centered]
    A --> E[Virtual machine]
    A --> F[Call and return]

    B --> B1[Communicating processes]
    B --> B2[Event-driven]

    B1 --> B11[Client and Server]
    B1 --> B12[Service-Oriented]
    B12 --> B121[Monolithic SOA]
    B12 --> B122[MicroServices]

    B2 --> B21[Implicit invocation]
    B2 --> B22[Explicit invocation]

    C --> C1[Batch sequential]
    C --> C2[Pipe-and-filter]

    D --> D1[Repository]
    D --> D2[Blackboard]

    E --> E1[Interpreter]
    E --> E2[Rule-based system]

    F --> F1[Main program and subroutine]
    F --> F2[Layered system]
    F --> F3[Data Abstraction]
    F3 --> F31[Abstract Data Types]
    F3 --> F32[Object-oriented]
```

![](img/Pasted_image_20261207085659.png)

## Monolithic vs Microservices

| ![](img/Pasted_image_20261207085801.png)                                                                                                                                                                                                                | ![](img/Pasted_image_20261207085809.png)                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| •*The whole system is a service to its users*<br>•*Inside the system, there may be multiple copies of the software running on a cluster of computers*<br>•*Requests are distributed to different copies through a load balancer to achieve scalability* | •*Inside a service provider, the components are also in service-oriented architecture*<br>•*A component (service in micro scale) has many instances created/terminated at runtime.*<br>•*Requests are distributed to different instances of micro-services through a load balancer* |

### Microservices (MS)

- **Components**: Services
    - Runs in its own process
    - Independently deployable
    - Each service is specialised in its own function
        - Each service implements one function and only a function
    - Fine granularity [+granularity]
        - Large in numbers, but small in size
- **Connectors**: Service request and response
    - Through a light weight communication facility
- **Configuration**: Dynamic, duplicated and distributed
    - *Distributed*: A service can be located on any machine in a cluster
    - *Duplicate*: A service may have multiple copies, if needed
    - *Dynamic*: A service can be dynamically created and terminated

[+granularity]: in comparison with monolithic approach

#### Design of Cloud Native Apps in MS

- Break the system into a collection of services of micro-scale
    - Simple responsibility: *Each service realizes one function only*
    - Domain driven design: *Analysis model –> Design model –> Code*
- Where to process data (Services on the cloud vs on devices)
    - Enabling parallel and distributed computation 
    - Reducing communication overhead
- Where to store data (On cloud vs on Device)
    - Reducing communication overhead (local processing vs upload raw data) 
    - Maintaining data consistency (eventual consistency vs ACID transactions) 
- Apply design patterns to further improve quality 
    - Tolerant of failures and lost of communication 
    - Location and replication of data (on cloud vs on client device)
    - Scalability for processing big data through scale out

## Design Principles

- How to break the system into a collection of components
    - ***Domain Driven Design**:* Components and their relationship to reflect the real-world structure
    - ***Simplicity**:* Each component realizes one function only
- How to distribute components to computers
    - Parallel and distributed computation 
        - Scalability through scale out vs scale up
            - Making components services for elastic scaling up/down 
            - Aggregate NoSQL vs Relational Database
    - Communication overhead
        - Reduction of communication overhead: e.g. 
            - Local processing before upload vs uploading raw data
            - Storing frequently accessed data locally 
    - Tolerant of failures [+Tolerant]
        - Replication of data [+Replication]
            - Storing data on cloud and/or on client device
            - Storing multiple copies of data on cloud

[+Tolerant]: *For example: Lost of communication connection, Server failures, Device failures, etc.*

[+Replication]: *This needs to maintain data consistency*

![](img/Pasted_image_20261207100942.png)

## Big Data in Monolithic Architecture

![](img/Pasted_image_20261207101119.png)

## Big Data in MicroServices Architecture

![](img/Pasted_image_20261207101229.png)

## Case Study: Mobile Restaurant Booking

**Step 1**: Overall architecture of the system

![](img/Pasted_image_20261207102246.png)

<span style="color: red"><i>Teamwork for the group to complete</i></span>

**Step 2**: Deliberate on the interfaces between subsystem and the component on the Cloud

![](img/Pasted_image_20261207102103.png)

**Step 3**: To design the internal structure of the subsystem, which include the components of the app and the microservices on the Cloud

![](img/Pasted_image_20261207102423.png)

<span style="color: red"><i>Individual work</i></span>

**Step 4**: [+4] A component of the system on the cloud may be used by more than one subsystem, such as an authentication component. Therefore, its function and interfaces provided by such a component must be made consistent so that the involved subsystem use the same interface and the same functionality. 

[+4]: Group to collaborate to resolve conflicts.

**Step 5**: The internal structures of the components in the component diagram should be designed by drawing a class diagram for the component. This class diagram should be a subset of the class diagram of Task 1.  

### Specification of Component: Example

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <tbody>
    <tr>
      <td style="width:22%;font-weight:bold;">Component</td>
      <td>Table Manager</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Description</td>
      <td>This is a microservice running on the Cloud to process customer's requests related to table booking.</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Type</td>
      <td>Microservice</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Required Interfaces:</td>
      <td>Check Access</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Provided Interfaces:</td>
      <td>Check Availability,<br>Reserve Table,<br>Allocate Table</td>
    </tr>
  </tbody>
</table>

### Specification of Connector (Interfaces): Example

<table border="1" cellspacing="0" cellpadding="6">
  <tr>
    <td width="15%"><strong>Interface<br>Name</strong></td>
    <td width="85%">Login</td>
  </tr>
  <tr>
    <td><strong>Provider</strong></td>
    <td>Restaurant Booking SaaS</td>
  </tr>
  <tr>
    <td rowspan="2">&nbsp;</td>
    <td><em>Operation</em>: customerLogin;</td>
  </tr>
  <tr>
    <td>
      <em>Request Parameters</em>: customerUserName, password, IPAddress;<br>
      <em>Response parameters</em>: accessCode, if Successful; errorMessage, if Failure<br>
      <em>Function</em>: Check if the customer’s password matches the stored password. If yes, return the accessCode; otherwise, an error message is returned. The accessCode will stored together with the IP address. Further access to secured function and data will check the accessCode against the stored IP address until it expires.
    </td>
  </tr>
  <tr>
    <td rowspan="2">&nbsp;</td>
    <td><em>Operation</em>: customerRegister;</td>
  </tr>
  <tr>
    <td>
      <em>Request Parameters</em>: customerUserName, password.<br>
      <em>Response</em>: customerID, if registration is success; otherwise, errorMessage<br>
      <em>Function</em>: The customerUserName is checked to see if already used. If not, the registration success, and the username and password is stored in the system; otherwise, returns an error message.
    </td>
  </tr>
</table>

### Specification of Component (Database): Example

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse;width:100%;">
  <tbody>
    <tr>
      <td style="width:24%;font-weight:bold;">Database Name:</td>
      <td>Customer Data</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Description</td>
      <td>The database stores information about customer's restaurant bookings and food orderings</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Type</td>
      <td>Relational Database</td>
    </tr>
    <tr>
      <td style="font-weight:bold;">Design</td>
      <td>Tables: Booking, Food Orders, Payment</td>
    </tr>
    <tr>
      <td><b>Table</b>: Booking</td>
      <td>Fields: Restaurant ID, Customer Id, Number of persons, Date, Arrival Time, FoodOrderID, PaymentID</td>
    </tr>
    <tr>
      <td><b>Table</b>: Food Orders</td>
      <td>Fields: OrderID, {MenuItemID, Quantity, UnitPrice}+ , TotalPrice</td>
    </tr>
    <tr>
      <td><b>Table</b>: Payment</td>
      <td>Fields: PaymentID, TypeOfPayment: (Cash, Credicard, DiscountVoucher), Amount, PaymentDetails</td>
    </tr>
  </tbody>
</table>

## Questions and Answers

- Question:
    - What if a member of the group is not responding to the group?
- Answer:
    - Each member to develop one subsystem.
    - The group to integrate three subsystems into one.
    - The marking will be based on these three subsystems regardless what is missing. No affect on your markings.
- Question:
    - What if a member is granted an extension?
- Answer:
    - The student who gets an extension emails the module leader so that setting of coursework deadline for him/her can be changed.
    - The student who gets an extension uploads the final version of the coursework by the extend deadline.
    - Other members need not to submit a draft at the normal deadline, but must make sure the correct version is uploaded to Student website.

---

Which type of interface should be used in the coursework?

- Dependance relation: Individual work **(Task 2-A)**.
- Lollipop notation: Team work **(Task 2-B)**.

What file should contain the description of components and connectors?

- It should be in the **Team work** (5 marks).

Source:
<a href="/obu/level6/software-engineering/week10/chc6173-2022-lecture-10-tutorial-archiectural-design-saas-2025.pptx" class="office-preview">
  chc6173-2022-lecture-10-tutorial-archiectural-design-saas-2025.pptx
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
