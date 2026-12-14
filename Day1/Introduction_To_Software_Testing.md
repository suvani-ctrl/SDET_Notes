# **Software Testing and Automation — Learning Notes**

## **1. What is Software Testing?**

Software testing is the process of checking whether a software application works as expected. It helps us identify problems, verify business requirements, and ensure that the application is reliable before customers use it.

Just like inspecting a car's brakes, tires, and engine before selling it to a customer, software testing involves checking different parts of an application before delivering it to users.

## **2. Why is Software Testing Important?**

Software defects can cause financial losses, security problems, incorrect information, and poor customer experiences. For example, if a banking application allows someone to log in with an incorrect password, it creates a serious security risk. Testing helps identify such problems before they affect actual customers.

## **3. Manual Testing**

Manual testing is the process of testing an application by performing actions yourself without using automated scripts. A tester opens the application, enters information, performs actions, and compares the actual behavior with the expected behavior.

## **4. Automation Testing**

Automation testing involves writing programming instructions that automatically perform testing activities and verify results. It is particularly useful for repetitive tests that need to be executed frequently.

Automation does not automatically discover every defect. The tester must decide what needs to be tested, provide instructions, and define the expected behavior.

## **5. Basic Testing Terminology**

**Test Scenario:** A high-level description of what needs to be tested, such as verifying login functionality.

**Test Case:** A specific set of instructions, inputs, and expected results used to verify a particular behavior.

**Expected Result:** What the application should do according to its requirements.

**Actual Result:** What the application actually does during testing.

**Defect or Bug:** A problem where the application's behavior does not meet its expected requirements.

**Test Coverage:** The extent to which identified requirements, functionality, risks, or code are covered by testing.

**Test Suite:** A collection of related test cases.

A 100% test pass rate does not mean the application is completely free of defects. It only means that all the executed tests passed.

## **6. Types of Software Testing**

### **Functional Testing**

Functional testing verifies whether a particular feature works according to its business requirements. For example, checking whether a customer can successfully log in using valid credentials.

### **Positive Testing**

Positive testing verifies application behavior when valid information is provided.

### **Negative Testing**

Negative testing verifies how the application behaves when invalid or unexpected information is provided, such as entering an incorrect password.

### **Boundary Value Testing**

Boundary value testing checks values around the minimum and maximum allowed limits. For example, if a password must contain between 8 and 20 characters, we test lengths such as 7, 8, 9, 19, 20, and 21.

### **UI Testing**

User Interface testing verifies the visible parts of an application, including buttons, textboxes, images, menus, and their behavior.

### **Usability Testing**

Usability testing evaluates how easy and convenient an application is for customers to understand and use.

### **Security Testing**

Security testing identifies weaknesses that could allow unauthorized access, information exposure, or misuse of the application.

### **Performance Testing**

Performance testing evaluates the application's speed, responsiveness, stability, and resource usage under different conditions.

### **Load Testing**

Load testing evaluates how an application behaves when multiple users or requests access it simultaneously under an expected workload.

### **Cross-Browser Testing**

Cross-browser testing verifies whether a website works correctly across different browsers, such as Chrome, Firefox, Edge, and Safari.

### **Responsive Testing**

Responsive testing verifies whether a website adjusts and functions correctly across different screen sizes, including desktops, tablets, and mobile phones.

### **Accessibility Testing**

Accessibility testing verifies whether an application can be used by people with disabilities, including users who depend on keyboards or screen readers.

### **Retesting**

Retesting verifies whether a previously reported defect has been successfully fixed.

### **Regression Testing**

Regression testing verifies whether existing functionality continues to work correctly after changes are made to the application.

### **Exploratory Testing**

Exploratory testing involves learning about the application, designing tests, and executing them simultaneously to discover unexpected problems.