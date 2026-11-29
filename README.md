<div align="center">

# 🏗️ Software Design — Questions & Answers

### Developing Questions · Complete Solution Set

![Course Title](https://img.shields.io/badge/Course%20Title-Software%20Engineering%20and%20Project%20Management-blue?style=for-the-badge)
![Marks](https://img.shields.io/badge/Total%20Marks-40-success?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions-8-orange?style=for-the-badge)
![Dept](https://img.shields.io/badge/Dept.-ICT%2C%20MBSTU-purple?style=for-the-badge)

**Submitted to:** Dr. Ziaur Rahman, Professor, Department of Information and Communication Technology

</div>

---

## 📌 Source of the Questions

The questions in this document were **collected from the question maker**:

| | |
|---|---|
| **Question Maker** | Al-Shahariar |
| **ID** | IT-24057 |
| **Topic** | Software Design: Developing Questions |
| **Total Marks** | 40 (8 questions × 5 marks) |

Each question below is written first, followed by its answer.

---

## 📑 Table of Contents

| # | Topic | Marks |
|---|-------|:-----:|
| [Q1](#q1--software-design-basics) | Software design basics | 5 |
| [Q2](#q2--modularity-decomposition-coupling--cohesion) | Modularity, coupling & cohesion, abstraction | 5 |
| [Q3](#q3--design-metrics) | Design metrics (CK suite) | 5 |
| [Q4](#q4--lcom2-and-lcom3-calculation) | LCOM2 / LCOM3 calculation | 5 |
| [Q5](#q5--architectural-styles) | Architectural styles | 5 |
| [Q6](#q6--mvc-and-ui-design-principles) | MVC and UI design principles | 5 |
| [Q7](#q7--gof-design-patterns) | GoF design patterns | 5 |
| [Q8](#q8--object-relational-mapping) | Object–relational mapping | 5 |

---

## Q1. Software Design Basics
**[5 Marks]**

> **(a)** Define software design.
> **(b)** In the case of software, what is the input of the design process?
> **(c)** Name the two basic steps of the design process and describe what each one produces.

### ✅ Answer

**(a) Definition**

Software design is the process of transforming the *what* (the requirements) into the *how* (a plan for building the system). It defines the structure of the software: its components, their interfaces, their relationships, and the data they use. It is both a **process** (making design decisions) and a **product** (the resulting design description).

**(b) Input of the design process**

For software, the input is the **requirements specification**, i.e. the Software Requirements Specification (SRS) produced during requirements analysis. It states what the system must do (functional requirements) and the qualities it must have (non-functional requirements such as performance, security and maintainability).

**(c) Two basic steps of the design process**

| Step | What it does | What it produces |
|------|--------------|------------------|
| **1. Architectural (high-level) design** | Decomposes the system into major components/subsystems and decides how they interact. | The **software architecture**: components, connectors and their relationships. |
| **2. Detailed (low-level) design** | Refines each component: its internal structure, algorithms, data structures and interfaces. | A **detailed design** (class/module specifications, algorithms, data structures) from which code can be written. |

```mermaid
flowchart LR
    A[Requirements / SRS] --> B[Architectural Design]
    B -->|Architecture| C[Detailed Design]
    C -->|Detailed design| D[Implementation]
```

---

## Q2. Modularity, Decomposition, Coupling & Cohesion
**[5 Marks]**

> Explain why modularity and decomposition are needed in large software. Using the idea of low coupling and high cohesion, explain what makes a good split between components. Then distinguish between abstraction, encapsulation and information hiding.

### ✅ Answer

**Why modularity and decomposition are needed**

A large system is too complex for one person to understand as a whole. **Decomposition** breaks the problem into smaller sub-problems, and **modularity** packages them into separate modules. This gives:

- **Manageable complexity**: each module can be understood on its own.
- **Parallel development**: different teams work on different modules at the same time.
- **Easier maintenance**: a change is usually confined to one module.
- **Reuse**: well-defined modules can be used in other systems.
- **Independent testing**: modules can be tested in isolation.

**What makes a good split: low coupling and high cohesion**

- **Cohesion** is how strongly the elements *inside* one module belong together. A good module does one well-defined job (**high cohesion**).
- **Coupling** is how strongly *different* modules depend on each other. Good modules interact through small, simple interfaces (**low coupling**).

A good split puts closely related responsibilities in the same component and leaves only thin, well-defined connections between components. Then a change inside one component rarely ripples into others.

| | High Cohesion + Low Coupling (good) | Low Cohesion + High Coupling (bad) |
|---|---|---|
| Understandability | Easy | Hard |
| Change impact | Local | Widespread |
| Reuse | Easy | Difficult |
| Testing | Simple | Complex |

**Abstraction vs. Encapsulation vs. Information Hiding**

| Concept | Meaning | Focus |
|---------|---------|-------|
| **Abstraction** | Showing only the essential features of something and ignoring unnecessary detail (e.g. a `List` interface that says *what* it does, not *how*). | **Design level**: what to expose |
| **Encapsulation** | Bundling data and the operations on it into a single unit (a class) and controlling access to it. | **Mechanism**: grouping and access control |
| **Information hiding** | Hiding design decisions that are likely to change inside a module, so other modules do not depend on them (Parnas). | **Principle**: protecting against change |

In short: abstraction decides *what to show*, encapsulation provides *the container*, and information hiding decides *what to conceal* so that change stays local.

---

## Q3. Design Metrics
**[5 Marks]**

> Define any five of the following design metrics in one or two sentences: CBO, LCOM, WMC (with McCabe complexity), RFC, DIT, NOC.

### ✅ Answer

These are the **Chidamber & Kemerer (CK) object-oriented metrics**.

| Metric | Full name | Definition |
|--------|-----------|------------|
| **CBO** | Coupling Between Objects | The number of other classes to which a class is coupled, i.e. classes whose methods or attributes it uses (or that use it). A high CBO means high coupling, which hurts reuse and maintenance. |
| **LCOM** | Lack of Cohesion of Methods | Measures how *dissimilar* the methods of a class are, based on whether they use the same attributes. A high LCOM means low cohesion, suggesting the class should be split. |
| **WMC** | Weighted Methods per Class | The sum of the complexities of all methods in a class. When each method is weighted by its **McCabe cyclomatic complexity** `V(G) = E − N + 2P` (edges − nodes + 2 × connected components, or the number of decision points + 1), WMC shows how complex and error-prone the class is. If every method is weighted 1, WMC is simply the number of methods. |
| **RFC** | Response For a Class | The number of methods that can be executed in response to a message received by an object of the class (the class's own methods plus the methods they call). A high RFC means more complexity and harder testing. |
| **DIT** | Depth of Inheritance Tree | The length of the longest path from a class up to the root of the inheritance hierarchy. A deeper tree means more inherited behaviour (more reuse, but more complexity and harder prediction). |
| **NOC** | Number of Children | The number of immediate subclasses of a class. A high NOC indicates wide reuse but also a greater impact if the parent class changes. |

---

## Q4. LCOM2 and LCOM3 Calculation
**[5 Marks]**

> A `Rectangle` class has four attributes (`x`, `y`, `width`, `height`) and three methods. The number of methods using each attribute is:
> `m = 3, a = 4, m_x = 2, m_y = 2, m_width = 3, m_height = 3 (Σ m_ai = 10)`
> Calculate LCOM2 and LCOM3 for this class. Then explain what the two values tell you about the cohesion of the class.

### ✅ Answer

**Given**

- Number of methods, **m = 3**
- Number of attributes, **a = 4**
- Σ m_ai = 2 + 2 + 3 + 3 = **10**

**LCOM2**

$$LCOM2 = 1 - \frac{\sum m_{a_i}}{m \cdot a} = 1 - \frac{10}{3 \times 4} = 1 - \frac{10}{12} = \frac{2}{12} \approx \mathbf{0.17}$$

**LCOM3** (Henderson-Sellers)

$$LCOM3 = \frac{m - \frac{1}{a}\sum m_{a_i}}{m - 1} = \frac{3 - \frac{10}{4}}{3 - 1} = \frac{3 - 2.5}{2} = \frac{0.5}{2} = \mathbf{0.25}$$

**Interpretation**

| Metric | Value | Range | Meaning |
|--------|:-----:|:-----:|---------|
| LCOM2 | **0.17** | 0 – 1 | Very close to 0 |
| LCOM3 | **0.25** | 0 – 2 (values above 1 are a warning sign) | Well below 1 |

Both values are **low**, which means the class has **high cohesion**. On average each attribute is used by 2.5 of the 3 methods, so nearly every method works on nearly every attribute. That is what we expect for a `Rectangle`, whose methods (such as area, perimeter and move) all work on the same shape data. The class is well designed and does not need to be split.

> 💡 Rule of thumb: LCOM = 0 means perfect cohesion; LCOM values near 1 (LCOM2) or above 1 (LCOM3) indicate a class that should probably be refactored.

---

## Q5. Architectural Styles
**[5 Marks]**

> Define each of the following architectural styles and give one example where it would be used: (a) Layered, (b) Event-based, (c) MVC, (d) Blackboard / Repository, (e) Pipes and Filters.

### ✅ Answer

**(a) Layered Architecture**
The system is organised into horizontal layers; each layer provides services to the layer above and uses services of the layer below. Typically: Presentation → Business Logic → Data Access → Database.
📍 *Example:* A web application, or the OSI / TCP-IP network stack.

**(b) Event-based Architecture**
Components communicate by **announcing and reacting to events** rather than calling each other directly. A producer publishes an event; interested consumers (subscribers) are notified and respond. Components are loosely coupled.
📍 *Example:* A GUI framework (button click events), or a publish/subscribe messaging system.

**(c) Model-View-Controller (MVC)**
Separates the application into **Model** (data and business logic), **View** (display) and **Controller** (handles user input and updates the model/view), so each can change independently.
📍 *Example:* A Java Servlet/JSP web application, or frameworks like Spring MVC and Django.

**(d) Blackboard / Repository**
A **central shared data store** (the blackboard/repository) holds the system's data. Independent components (knowledge sources) read from it and write to it; they do not talk to each other directly.
📍 *Example:* An IDE/compiler tool-set sharing a project repository, or a speech-recognition system.

**(e) Pipes and Filters**
Processing is split into independent **filters** that each transform data; **pipes** carry the output of one filter to the input of the next. Filters do not know about each other.
📍 *Example:* The Unix command line (`cat file | grep error | sort | uniq`), or a compiler pipeline (lexer → parser → code generator).

```mermaid
flowchart LR
    I[Input] --> F1[Filter 1] -->|pipe| F2[Filter 2] -->|pipe| F3[Filter 3] --> O[Output]
```

---

## Q6. MVC and UI Design Principles
**[5 Marks]**

> Explain the roles of the Model, the View and the Controller in MVC. Why can the user interface be described as a combination of the View and the Controller? Then explain how the UI design principles of consistency and recoverability should show up in such an interface.

### ✅ Answer

**Roles in MVC**

| Component | Role |
|-----------|------|
| **Model** | Holds the application's data and business rules. It is independent of the UI and notifies the view when its state changes. |
| **View** | Presents the model's data to the user (screens, tables, charts). It contains no business logic. |
| **Controller** | Receives user input (clicks, form submissions), interprets it, and updates the model and/or selects the view to show. |

```mermaid
flowchart LR
    U((User)) -->|input| C[Controller]
    C -->|updates| M[Model]
    M -->|state change| V[View]
    V -->|displays to| U
    C -.->|selects| V
```

**Why the UI = View + Controller**

The user interface has two jobs: it **shows** information (output) and it **accepts** the user's actions (input). The View handles the output and the Controller handles the input. Together they form everything the user sees and touches, while the Model stays behind the scenes. That is why the UI is described as the combination of the two.

**UI design principles in such an interface**

- **Consistency:** the same actions, terms, colours, layouts and shortcuts should behave the same way everywhere. In MVC, using shared views/templates and one controller convention for similar actions gives a uniform look and behaviour, so users learn once and can predict what happens next.
- **Recoverability:** users must be able to recover from mistakes. The interface should offer **undo/redo**, confirmation before destructive actions (e.g. "Delete this record?"), clear error messages with a way forward, and the ability to cancel or go back. In MVC the controller can keep a history of commands and the model can restore a previous state.

---

## Q7. GoF Design Patterns
**[5 Marks]**

> Classify any five of the following GoF patterns as Creational, Structural or Behavioral, and state their intent in one line: Factory Method, Singleton, Adapter, Decorator, Strategy, Observer.

### ✅ Answer

| Pattern | Category | Intent (one line) |
|---------|:--------:|-------------------|
| **Factory Method** | 🟢 Creational | Define an interface for creating an object, but let subclasses decide which class to instantiate. |
| **Singleton** | 🟢 Creational | Ensure a class has only one instance and provide a global point of access to it. |
| **Adapter** | 🔵 Structural | Convert the interface of a class into another interface that clients expect, so incompatible classes can work together. |
| **Decorator** | 🔵 Structural | Attach additional responsibilities to an object dynamically, as a flexible alternative to subclassing. |
| **Strategy** | 🟠 Behavioral | Define a family of interchangeable algorithms, encapsulate each one, and let the algorithm vary independently from the client. |
| **Observer** | 🟠 Behavioral | Define a one-to-many dependency so that when one object changes state, all its dependents are notified and updated automatically. |

---

## Q8. Object–Relational Mapping
**[5 Marks]**

> Explain how objects are mapped to database tables in an enterprise application. Describe when Foreign Key Mapping and when Association Table Mapping are used, with one example for each. Finally, give one advantage and one disadvantage of Single Table Inheritance and of Class Table Inheritance.

### ✅ Answer

**How objects are mapped to tables**

Enterprise applications use object-oriented code but store data in relational databases. Object–relational mapping bridges the two:

- a **class** maps to a **table**,
- an **object (instance)** maps to a **row**,
- an **attribute** maps to a **column**,
- the object's identity maps to a **primary key**,
- **relationships** between objects map to **foreign keys** or extra tables,
- **inheritance** is mapped using one of several strategies (single table, class table, concrete table).

Frameworks such as Hibernate/JPA automate this mapping.

**Foreign Key Mapping**

Used for **one-to-one, one-to-many and many-to-one** relationships. The "many" side's table stores a **foreign key** column that references the primary key of the "one" side.

📍 *Example:* One `Department` has many `Employee`s. The `Employee` table has a `department_id` column referencing `Department.id`.

```sql
CREATE TABLE Department (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE Employee   (id INT PRIMARY KEY, name VARCHAR(50),
                         department_id INT REFERENCES Department(id));
```

**Association Table Mapping**

Used for **many-to-many** relationships. A relational table cannot hold a multi-valued foreign key, so a separate **association (join) table** stores pairs of foreign keys, one for each side.

📍 *Example:* A `Student` can enrol in many `Course`s and a `Course` has many `Student`s. An `Enrollment(student_id, course_id)` table links them.

```sql
CREATE TABLE Enrollment (student_id INT REFERENCES Student(id),
                         course_id  INT REFERENCES Course(id),
                         PRIMARY KEY (student_id, course_id));
```

**Inheritance mapping: advantages and disadvantages**

| Strategy | How it works | ✅ Advantage | ❌ Disadvantage |
|----------|--------------|--------------|-----------------|
| **Single Table Inheritance** | The whole class hierarchy is stored in **one table**, with a type (discriminator) column. | Simple; no joins are needed, so queries are fast and refactoring is easy. | Many columns are `NULL` for subclass-specific fields, wasting space and weakening constraints; the table can grow wide. |
| **Class Table Inheritance** | **One table per class** in the hierarchy; subclass tables hold only their own fields and link to the parent by key. | Clean, normalised structure that closely mirrors the object model; no wasted `NULL` columns. | Loading an object needs **joins** across several tables, which reduces performance and complicates queries. |

---

<div align="center">

## 👨‍🎓 Submitted By

| | |
|---|---|
| **Name** | **MOHAMMED AZRAF HOSSAIN AFSIN** |
| **ID** | **IT-24054** |
| **Department** | Information and Communication Technology (ICT) |
| **Institution** | Mawlana Bhashani Science and Technology University (MBSTU) |
| **Submitted to** | Dr. Ziaur Rahman, Professor, Department of Information and Communication Technology, MBSTU |

*Questions collected from the question maker: Al-Shahariar (IT-24057)*

⭐ *Thank you, sir, for the opportunity to learn.* ⭐

</div>
