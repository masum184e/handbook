---
title: Introduction
sidebar_position: 1
---

**Software testing** is the process of evaluating and verifying a software application or system to determine whether it works correctly according to specified requirements.

The main purpose of software testing is to identify defects (bugs), prevent failures, improve software quality, and ensure that the software meets user expectations.

In simple words, software testing means checking whether a software application works as expected or not.

**Example:**

Suppose a company develops an online banking application. Software testers check whether:

- Users can register successfully.
- Users can log in with valid credentials.
- Incorrect passwords are rejected.
- Money transfers work correctly.
- Account balances are updated accurately.
- Transaction histories are displayed correctly.
- The application protects users' financial information.

If any functionality does not work as expected, testers report the issue to developers so that it can be fixed.

**Importance of Software Testing**

Software testing is important because even a small software defect can cause significant problems.

The major reasons for software testing are:

1. **Finding Bugs and Defects**: Testing identifies errors in software before it reaches end users.

2. **Improving Software Quality**: It ensures that the software performs according to the required specifications.

3. **Ensuring Security**: Testing helps identify security vulnerabilities, unauthorized access, and data leakage.

4. **Improving Reliability**: It ensures that the application works consistently under different conditions.

5. **Reducing Development Costs**: Finding and fixing defects early is generally less expensive than fixing them after deployment.

6. **Improving User Satisfaction**: A properly tested application provides a better user experience.

7. **Ensuring Performance**: Testing checks whether the application works efficiently under different workloads.

8. **Verifying Requirements**: It ensures that the developed software meets business and customer requirements.

**Objectives of Software Testing**

The main objectives of software testing include:

1. Detecting defects in software.
2. Verifying that all requirements are implemented.
3. Validating that the software meets user expectations.
4. Ensuring the application is secure.
5. Checking software performance and efficiency.
6. Ensuring compatibility with different devices and operating systems.
7. Preventing software failures.
8. Improving maintainability and reliability.
9. Reducing the risk of software failure.
10. Providing confidence before software release.

## Software Testing Life Cycle (STLC)

The **Software Testing Life Cycle (STLC)** is a systematic process followed by software testers to perform testing activities.

It consists of six major phases.

1. **Requirement Analysis**: Understand and analyze the software requirements.
2. **Test Planning**: Prepare the testing strategy, resources, schedule, and budget.
3. **Test Scenario Preparation**: Identify what features and business
3. **Test Case Development**: Create test cases and test data.
4. **Test Environment Setup**: Prepare the hardware, software, tools, and environment.
5. **Test Execution**: Execute test cases and compare actual results with expected results.
7. **Defect Reporting**: Report failed test cases with steps to reproduce, actual results, expected results, and supporting evidence.
8. **Retesting and Regression Testing**: Verify bug fixes and ensure existing functionality has not been affected.
6. **Test Closure**: Prepare reports, analyze results, and document lessons learned.

#### Phase 1: Requirement Analysis

In this phase, testers study the software requirements and understand what the application should do.

Activities:

- Analyze functional requirements.
- Analyze non-functional requirements.
- Identify testable requirements.
- Communicate with developers and business analysts.
- Identify potential risks.

**Example:** For a login system, testers identify requirements such as valid login, invalid login, password recovery, and account locking.

#### Phase 2: Test Planning

In this phase, the test manager or test lead prepares the testing plan.

Activities:

- Define testing scope.
- Select testing methods.
- Estimate testing time and cost.
- Assign responsibilities.
- Select testing tools.
- Identify risks.
- Define entry and exit criteria.

**Example:** A team decides to test a banking application using manual testing and automated testing within three weeks.

#### Phase 3: Test Case Development

A test case is a set of instructions used to verify a particular functionality.

Activities:

- Create test cases.
- Prepare test data.
- Review test cases.
- Create test scripts.
- Map test cases to requirements.

**Example:**

| Test case                         | Expected result              |
| --------------------------------- | ---------------------------- |
| Enter valid username and password | Login successful             |
| Enter incorrect password          | Error message displayed      |
| Leave username empty              | Validation message displayed |
| Enter invalid email format        | Invalid email warning        |

#### Phase 4: Test Environment Setup

The testing environment is prepared before test execution.

It may include:

- Operating systems.
- Web browsers.
- Databases.
- Servers.
- Testing tools.
- Network configurations.
- Test accounts and test data.

**Example:** A tester prepares a Windows computer, Chrome browser, test server, and database to test a web application.

#### Phase 5: Test Execution

In this phase, testers execute test cases and compare actual results with expected results.

Activities:

- Execute test cases.
- Record actual results.
- Mark test cases as Pass or Fail.
- Report defects.
- Retest fixed defects.
- Perform regression testing.

#### Phase 6: Test Closure

This is the final phase of STLC.

Activities:

- Check test completion.
- Prepare test summary reports.
- Analyze defects.
- Document lessons learned.
- Archive test documents.
- Provide testing sign-off when appropriate.

## Types of Software Testing

Software testing has many types. They are commonly classified into functional and non-functional testing.

### Functional Testing

Functional testing checks whether the software functions according to its specified requirements.

Functional testing includes several testing levels and specialized testing types.

**1. Unit Testing**

- Unit testing verifies individual components or functions of an application independently.
- Example: Testing whether a function correctly calculates the total price of products.
- Usually performed by developers.

**2. Integration Testing**

- Integration testing verifies whether two or more modules work correctly when connected.
- Example: Checking whether the login module correctly communicates with the database to validate user credentials.

**3. System Testing**

- System testing verifies the complete application as a whole against its functional requirements.
- Example: Testing the complete shopping process, from login to order confirmation.

**4. User Acceptance Testing (UAT)**

- UAT verifies whether the application meets business needs and is ready for actual users.
- Example: A business client checks whether the shopping application supports the required order and payment processes.

Other important types include:

| Testing type        | Purpose                                                                |
| ------------------- | ---------------------------------------------------------------------- |
| Smoke Testing       | Checks whether the critical features of a new build work.              |
| Sanity Testing      | Checks specific functionality after a small change or bug fix.         |
| Regression Testing  | Ensures existing functionality still works after code changes.         |
| Retesting           | Verifies whether a previously reported defect has been fixed.          |
| Interface Testing   | Checks communication between different systems or modules.             |
| End-to-End Testing  | Validates complete business workflows from beginning to end.           |
| Exploratory Testing | Tests the application through learning, investigation, and experience. |

**Important:** Unit, integration, system, and acceptance testing are commonly described as testing levels. Smoke, sanity, regression, and retesting describe testing approaches or activities. They can all involve functional verification.

### Non-Functional Testing

Non-functional testing evaluates how well the software performs rather than what functions it performs.

Important types include:

1. **Performance Testing**: Checks the speed, responsiveness, stability, and scalability of software.

    - **Load Testing**: Checks how the application behaves under an expected number of users or workload.

       - Example: Testing a website with 5,000 simultaneous users.

    - **Stress Testing**: Checks how the system behaves beyond its normal operating capacity.

        - Example: Testing how a website behaves when traffic exceeds its expected maximum.

4. **Security Testing**: Identifies vulnerabilities and verifies that the application protects data and prevents unauthorized access.

5. **Usability Testing**: Checks whether the application is easy to understand and use.

6. **Compatibility Testing**: Checks whether software works on different browsers, devices, operating systems, and screen sizes.

7. **Reliability Testing**: Checks whether the software performs consistently over an extended period.

8. **Scalability Testing**: Checks whether the system can handle increasing workloads by adding resources.

9. **Recovery Testing**: Checks whether the application can recover after system failures, crashes, or network interruptions.

10. **Installation Testing**: Verifies whether software can be installed, upgraded, and uninstalled correctly.

### Functional Testing vs Non-Functional Testing

These are two important categories of software testing.

| Functional Testing                   | Non-Functional Testing                                             |
| ------------------------------------ | ------------------------------------------------------------------ |
| Checks what the system does.         | Checks how well the system performs.                               |
| Validates business functionality.    | Validates quality attributes.                                      |
| Focuses on functional requirements.  | Focuses on performance, usability, security, reliability, etc.     |
| Example: Verify login functionality. | Example: Verify login response time under heavy load.              |
| Example: Verify payment processing.  | Example: Verify system stability during thousands of transactions. |

**Functional testing:**

- Can the user log in with valid credentials?
- Is an error displayed for invalid credentials?
- Does the forgot-password functionality work?

**Non-functional testing:**

- Does login complete within 2 seconds?
- Can 5,000 users log in simultaneously?
- Is the password securely protected?
- Does the login page work across supported browsers?
- Is the login page accessible to screen-reader users?

## Levels of Software Testing

Software testing is generally divided into four major levels.

1. **Unit Testing**

    - Unit testing verifies individual components or functions of software independently.
    - Usually performed by developers.
    - Example: Testing whether a function correctly calculates the total price of products.

2. **Integration Testing**

    - Integration testing checks whether different modules work correctly together.
    - Example: Checking whether the login module correctly communicates with the database.

3. **System Testing**

    - System testing evaluates the complete integrated application.
    - Example: Testing an entire online shopping application, including login, product search, cart, payment, and order tracking.

4. **Acceptance Testing**

    - Acceptance testing verifies whether the software meets business requirements and is ready for use.
    - Usually performed by customers, end users, or business representatives.
    - Example: A customer verifies that an online banking system meets the required banking operations.

## Manual Testing vs Automation Testing

There are two major approaches to executing software tests.

- **Manual Testing** Human-executed testing
- **Automation Testing** Tool and script-based testing

| Manual Testing                      | Automation Testing                   |
| ----------------------------------- | ------------------------------------ |
| Performed by humans                 | Performed using scripts and tools    |
| Generally slower for repeated tests | Faster for repeated tests            |
| Does not require automation scripts | Requires scripts and technical setup |
| Useful for exploratory testing      | Useful for regression testing        |
| More dependent on human effort      | Reduces repetitive human effort      |
| Can be subjective                   | Provides consistent execution        |

## Software Testing Techniques

Testing techniques help testers design effective test cases.

### Black Box Testing

Black box testing checks software functionality without examining its internal source code.

The tester provides inputs and checks outputs.

Example: Entering a username and password into a login page and checking the result.

### White Box Testing

White box testing examines the internal structure, logic, code, and execution paths of a program.

Example: Checking whether all branches of an if-else statement have been executed.

### Grey Box Testing

Grey box testing combines black box and white box approaches.

The tester has partial knowledge of the internal system.

Example: Testing an application while having knowledge of its database structure.

### Boundary Value Analysis (BVA)

This technique tests values at the boundaries of an input range.

Example:

Suppose an application accepts ages from 18 to 60.

| Input | Expected result |
| ----- | --------------- |
| 17    | Invalid         |
| 18    | Valid           |
| 19    | Valid           |
| 59    | Valid           |
| 60    | Valid           |
| 61    | Invalid         |

### Equivalence Partitioning

This technique divides input data into groups that are expected to behave similarly.

Example:

If an application accepts ages from 18 to 60, the input groups are:

- Below 18: Invalid group.
- 18–60: Valid group.
- Above 60: Invalid group.

A tester selects representative values from each group.

### Decision Table Testing

This technique tests combinations of conditions and their corresponding results.

Example: A user can access an account only if the username and password are correct.

| Username correct | Password correct | Result           |
| ---------------- | ---------------- | ---------------- |
| Yes              | Yes              | Login successful |
| Yes              | No               | Login rejected   |
| No               | Yes              | Login rejected   |
| No               | No               | Login rejected   |

### State Transition Testing

This technique verifies how software behaves when it moves from one state to another.

Example: An account may become locked after several consecutive failed login attempts.

## Important Software Testing Terminology

Understanding testing terminology is essential for becoming a software tester.

| Term               | Meaning                                          |
| ------------------ | ------------------------------------------------ |
| Error              | A human mistake during development               |
| Defect/Bug         | A flaw in the software                           |
| Failure            | Software does not perform as expected            |
| Test Case          | Instructions for verifying a functionality       |
| Test Scenario      | A high-level situation or functionality to test  |
| Test Suite         | A collection of test cases                       |
| Test Data          | Data used during testing                         |
| Test Plan          | Document describing testing activities           |
| Test Script        | Instructions or code used to execute tests       |
| Test Environment   | Setup in which testing is performed              |
| Defect Report      | Documentation of an identified defect            |
| Severity           | Impact of a defect on the system                 |
| Priority           | Urgency of fixing a defect                       |
| Retesting          | Checking a defect after it has been fixed        |
| Regression Testing | Checking that existing functionality still works |

### Severity vs Priority

These two terms are frequently asked about in software testing interviews.

**Severity:** How seriously a defect affects the system.
**Priority:** How urgently the defect should be fixed.

Example:

- A payment failure is usually high severity and high priority.
- A spelling mistake on the homepage may be low severity but high priority if it appears in a major company announcement.

## Bug Life Cycle

The bug life cycle describes the different stages a defect passes through from identification to closure.

**Typical Bug Life Cycle**

- **New**: Tester identifies and reports a defect
- **Assigned**: Defect assigned to a developer
- **In Progress**: Developer investigates and fixes the defect
- **Fixed**: Developer provides the corrected build
- **Retesting**: Tester verifies the correction
- **Closed**: Defect is successfully resolved

Other possible states include Reopened, Rejected, Deferred, Duplicate, and Cannot Reproduce.

## Test Case

**Test Case Document**

| Field            | Details                                                       |
| ---------------- | ------------------------------------------------------------- |
| Project Name     | Online Shopping Website                                       |
| Module           | User Login                                                    |
| Test Case ID     | TC_LOGIN_001                                                  |
| Test Scenario    | Verify login with valid credentials                           |
| Test Designed By | QA Tester                                                     |
| Test Type        | Functional Testing                                            |
| Priority         | High                                                          |
| Severity         | High                                                          |
| Preconditions    | User must have a registered account                           |
| Test Environment | Chrome Browser, Windows 11                                    |
| Test Data        | Email: user\@test.com; Password: Test\@123                    |
| Expected Result  | User should log in successfully and navigate to the dashboard |
| Actual Result    | To be filled after execution                                  |
| Status           | Not Executed                                                  |

**Detailed Test Steps**

| Step | Action                 | Expected Result                       |
| ---- | ---------------------- | ------------------------------------- |
| 1    | Open the website       | Website should load successfully      |
| 2    | Click the Login button | Login page should appear              |
| 3    | Enter registered email | Email should be accepted              |
| 4    | Enter valid password   | Password should be accepted           |
| 5    | Click Submit/Login     | Login request should be processed     |
| 6    | Verify the result      | User should navigate to the dashboard |

**More Test Cases for Login Functionality**

A professional tester should not test only successful login. Different positive and negative scenarios must be covered.

| Test Case ID | Test Scenario                  | Expected Result                 |
| ------------ | ------------------------------ | ------------------------------- |
| TC_LOGIN_001 | Login with valid credentials   | Login successful                |
| TC_LOGIN_002 | Login with invalid email       | Error message displayed         |
| TC_LOGIN_003 | Login with incorrect password  | Error message displayed         |
| TC_LOGIN_004 | Login with empty email         | Required field validation       |
| TC_LOGIN_005 | Login with empty password      | Required field validation       |
| TC_LOGIN_006 | Login with both fields empty   | Validation messages displayed   |
| TC_LOGIN_007 | Login with unregistered email  | Login rejected                  |
| TC_LOGIN_008 | Verify password masking        | Password should be hidden       |
| TC_LOGIN_009 | Click Forgot Password          | Password recovery page opens    |
| TC_LOGIN_010 | Click Remember Me              | Remember-me functionality works |
| TC_LOGIN_011 | Verify logout                  | User should be logged out       |
| TC_LOGIN_012 | Access dashboard without login | Access should be denied         |

**Bug Report Example**

Suppose you execute TC_LOGIN_003 and discover that the application allows users to log in with an incorrect password.

You should report the defect as follows:

**Bug Report: Open**

| Field             | Details                                    |
| ----------------- | ------------------------------------------ |
| Bug ID            | BUG_LOGIN_001                              |
| Related Test Case | TC_LOGIN_003                               |
| Bug Title         | User can log in with an incorrect password |
| Module            | Login                                      |
| Severity          | Critical                                   |
| Priority          | High                                       |
| Environment       | Chrome, Windows 11                         |
| Status            | New                                        |

**Steps to Reproduce**

1. Open the website.
2. Navigate to the login page.
3. Enter a registered email.
4. Enter an incorrect password.
5. Click Login.

**Expected Result:** The system should reject the login request and display an appropriate error message.

**Actual Result:** The system allows the user to access the dashboard despite the incorrect password.

**Blank Test Case Template for Practice**

You can use this template when testing any software application.

| Field           | Your Information      |
| --------------- | --------------------- |
| Test Case ID    |                       |
| Test Scenario   |                       |
| Preconditions   |                       |
| Test Steps      |                       |
| Test Data       |                       |
| Expected Result |                       |
| Actual Result   |                       |
| Status          | Pass / Fail / Blocked |
| Priority        | High / Medium / Low   |
