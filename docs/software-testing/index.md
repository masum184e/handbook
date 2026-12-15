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

## AskIIT Login Module – Software Testing Report

### STLC-1: Requirement Analysis

#### Functional Requirements

The following functional requirements define the expected behaviour of the AskIIT login module.

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-01 | User can enter an email address. | High |
| REQ-02 | User can enter a password. | High |
| REQ-03 | Email and password fields are required. | High |
| REQ-04 | Password visibility can be toggled. | Medium |
| REQ-05 | Login submits a POST request to the authentication API. | Critical |
| REQ-06 | Successful authentication redirects the user to the dashboard. | Critical |
| REQ-07 | Authentication credentials or tokens are handled according to the security policy. | Critical |
| REQ-08 | Invalid credentials display an appropriate error message. | High |
| REQ-09 | Loading state prevents duplicate submissions. | Medium |
| REQ-10 | API and network failures are handled gracefully. | High |

#### Non-Functional Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| NREQ-01 | Login credentials must be transmitted over HTTPS in production. | Critical |
| NREQ-02 | Passwords must not be exposed in application logs. | Critical |
| NREQ-03 | Authentication errors must not reveal whether an account exists. | High |
| NREQ-04 | Login API 95th-percentile response time ≤ 1,000 ms under normal load (target to be confirmed by the team). | High |
| NREQ-05 | The login interface must work on desktop and mobile screens. | Medium |
| NREQ-06 | Form controls must support keyboard navigation. | High |
| NREQ-07 | Validation and error messages must be understandable and accessible. | Medium |
| NREQ-08 | Authentication sessions must expire according to the security policy. | High |
| NREQ-09 | Repeated failed login attempts must be handled by the rate-limiting policy. | High |
| NREQ-10 | The application must handle unexpected API responses without crashing. | High |

### STLC-2: Test Planning

#### Testing Strategy

All automated testing uses JavaScript/TypeScript tools. The FastAPI backend is tested as a black box over HTTP, so no Python test code is needed.

| Testing Level | Scope | Tool |
| --- | --- | --- |
| Unit Testing | Validation and utility functions | Jest (via `next/jest`) |
| Component Testing | Login form and UI interactions | Jest + React Testing Library + user-event |
| API Mocking | Simulated API success, errors and failures in component tests | MSW (Mock Service Worker) |
| API Integration Testing | `POST /auth/login` on a running test server | Jest + Supertest |
| End-to-End Testing | Complete login workflow in a real browser | Playwright |
| Accessibility Testing | Keyboard access, labels, ARIA | jest-axe + @axe-core/playwright |
| Security Testing | Tokens, cookies, error messages, rate limiting | Supertest + Playwright + manual checks |
| Performance Testing | Response time and error rate under load | k6 |
| Compatibility Testing | Browsers and screen sizes | Playwright projects (Chromium, Firefox, WebKit, mobile emulation) |
| Regression Testing | Re-run of all automated suites | Jest + Playwright (locally or in CI) |

#### Test Environment

| Component | Configuration |
| --- | --- |
| Frontend | Next.js 15, React 19 |
| Backend | FastAPI |
| Database | PostgreSQL |
| Runtime for tests | Node.js LTS |
| Unit / Component Runner | Jest |
| API Mocking | MSW |
| API Testing | Supertest |
| Browser Testing | Playwright |
| Performance Testing | k6 |
| Browsers | Chromium, Firefox, WebKit |
| Environment | Local / staging test environment |

> **Important:** Testing must use an isolated environment and synthetic accounts. Production passwords and production user records must never be used.

### STLC-3: Test Scenario Preparation

#### Functional Test Scenarios

| Scenario ID | Test Scenario |
| --- | --- |
| FTS-01 | Verify that the login page loads correctly. |
| FTS-02 | Verify login using valid credentials. |
| FTS-03 | Verify login using an unknown email. |
| FTS-04 | Verify login using an incorrect password. |
| FTS-05 | Verify login with an empty email field. |
| FTS-06 | Verify login with an empty password field. |
| FTS-07 | Verify login with both fields empty. |
| FTS-08 | Verify email format validation. |
| FTS-09 | Verify password visibility toggle. |
| FTS-10 | Verify loading state and duplicate submission prevention. |
| FTS-11 | Verify authentication token or session handling. |
| FTS-12 | Verify redirection after successful authentication. |
| FTS-13 | Verify HTTP 401 error handling. |
| FTS-14 | Verify HTTP 500 error handling. |
| FTS-15 | Verify network failure handling. |
| FTS-16 | Verify malformed API response handling. |
| FTS-17 | Verify error behaviour during retry. |
| FTS-18 | Verify form submission using the Enter key. |

#### Non-Functional Test Scenarios

| Scenario ID | Test Scenario |
| --- | --- |
| NFTS-01 | Verify secure transmission of login credentials. |
| NFTS-02 | Verify passwords are not exposed in logs. |
| NFTS-03 | Verify generic authentication error messages. |
| NFTS-04 | Verify login response time under normal load. |
| NFTS-05 | Verify responsiveness on mobile screens. |
| NFTS-06 | Verify keyboard accessibility. |
| NFTS-07 | Verify error-message readability and accessibility. |
| NFTS-08 | Verify session expiration. |
| NFTS-09 | Verify rate limiting for repeated failed logins. |
| NFTS-10 | Verify compatibility across supported browsers. |

### STLC-4: Test Case Development

Each test case lists its condition, expected result, priority and the tool that automates it.

#### Functional Test Cases

| Test ID | Condition / Input | Expected Result | Priority | Tool |
| --- | --- | --- | --- | --- |
| FTC-01 | Open `/signin`. | Login form renders correctly. | High | Playwright |
| FTC-02 | Enter valid email and password. | Authentication succeeds and dashboard opens. | Critical | Playwright |
| FTC-03 | Enter an unknown email. | Generic authentication error appears. | High | Jest + Supertest |
| FTC-04 | Enter an incorrect password. | Generic authentication error appears. | High | Jest + Supertest |
| FTC-05 | Leave email empty. | Required-field validation appears. | High | Jest + RTL |
| FTC-06 | Leave password empty. | Required-field validation appears. | High | Jest + RTL |
| FTC-07 | Leave both fields empty. | Required-field validation appears; no request is sent. | High | Jest + RTL + MSW |
| FTC-08 | Enter an invalid email format. | Invalid email is rejected. | High | Jest + RTL |
| FTC-09 | Click the password visibility icon. | Field switches between hidden and visible. | Medium | Jest + RTL |
| FTC-10 | Submit the login form. | Loading indicator appears while processing. | Medium | Jest + RTL + MSW |
| FTC-11 | Click submit rapidly several times. | Only one authentication request is sent. | High | Jest + RTL + MSW |
| FTC-12 | API returns a valid authentication response. | Token/session is stored according to policy. | Critical | Playwright |
| FTC-13 | API returns HTTP 200 with a valid body. | User is redirected to the dashboard. | Critical | Jest + RTL (mocked router) |
| FTC-14 | API returns HTTP 401. | Authentication error appears. | High | Jest + RTL + MSW |
| FTC-15 | API returns HTTP 500. | Generic server error appears. | High | Jest + RTL + MSW |
| FTC-16 | API is unreachable. | Network error appears; app does not crash. | High | Jest + RTL + MSW |
| FTC-17 | API returns malformed JSON. | Response is handled gracefully. | Medium | Jest + RTL + MSW |
| FTC-18 | Press Enter in the password field. | Form submits. | Medium | Jest + RTL + user-event |

#### Non-Functional Test Cases

| Test ID | Condition / Input | Expected Result | Priority | Tool |
| --- | --- | --- | --- | --- |
| NFTC-01 | Submit credentials on the production/staging URL. | Request uses HTTPS. | Critical | Playwright + manual |
| NFTC-02 | Log in, then inspect frontend and backend logs. | Passwords and tokens are not logged. | Critical | Manual |
| NFTC-03 | Compare unknown-email and wrong-password responses. | Status and message are identical. | High | Jest + Supertest |
| NFTC-04 | Run the login load test. | p95 ≤ 1,000 ms and error rate < 1%. | High | k6 |
| NFTC-05 | Open the login page on mobile viewports. | Layout is responsive and usable. | Medium | Playwright |
| NFTC-06 | Navigate the form with Tab, Shift+Tab and Enter. | All controls reachable in logical order. | High | Playwright + jest-axe |
| NFTC-07 | Inspect validation messages. | Messages are clear and announced to screen readers. | Medium | jest-axe + manual |
| NFTC-08 | Let a session expire (short expiry in test config). | Expired token is rejected (401). | High | Jest + Supertest |
| NFTC-09 | Send repeated failed logins. | Rate limit is enforced (e.g. HTTP 429). | High | Jest + Supertest |
| NFTC-10 | Run the E2E suite in each browser project. | Behaviour is consistent. | Medium | Playwright |
| NFTC-11 | Inspect the URL after login. | No token in URL parameters. | Critical | Playwright |
| NFTC-12 | Inspect the password field on load. | Password is masked by default. | Medium | Jest + RTL |
| NFTC-13 | Test at several screen resolutions. | No overflow or broken controls. | Medium | Playwright |
| NFTC-14 | Simulate unexpected API responses. | App stays stable and shows feedback. | High | Jest + RTL + MSW |
| NFTC-15 | Inspect session cookies (if cookie-based auth is used). | `Secure`, `HttpOnly` and `SameSite` are set. | Critical | Playwright (`context.cookies()`) |

#### Requirement Traceability

| Requirement | Test Cases |
| --- | --- |
| REQ-01 – REQ-03 | FTC-05, FTC-06, FTC-07, FTC-08 |
| REQ-04 | FTC-09, NFTC-12 |
| REQ-05 – REQ-07 | FTC-02, FTC-12, FTC-13, NFTC-11, NFTC-15 |
| REQ-08 | FTC-03, FTC-04, FTC-14 |
| REQ-09 | FTC-10, FTC-11 |
| REQ-10 | FTC-15, FTC-16, FTC-17, NFTC-14 |
| NREQ-01 – NREQ-03 | NFTC-01, NFTC-02, NFTC-03 |
| NREQ-04 | NFTC-04 |
| NREQ-05 – NREQ-07 | NFTC-05, NFTC-06, NFTC-07, NFTC-13 |
| NREQ-08 – NREQ-10 | NFTC-08, NFTC-09, NFTC-10, NFTC-14 |

#### Test Data

Synthetic accounts are created in the test database. Credentials are read from a `.env.test` file rather than hard-coded in test files.

| Test Data ID | Email | Password | Purpose |
| --- | --- | --- | --- |
| TD-01 | `valid@example.test` | `ValidTest123!` | Valid credentials |
| TD-02 | `unknown@example.test` | `ValidTest123!` | Unknown account |
| TD-03 | `valid@example.test` | `WrongPassword123!` | Incorrect password |
| TD-04 | *Empty* | *Empty* | Required-field validation |
| TD-05 | `invalid-email` | `ValidTest123!` | Invalid email format |
| TD-06 | `valid@example.test` | *Empty* | Missing password |
| TD-07 | *Empty* | `ValidTest123!` | Missing email |
| TD-08 | `session@example.test` | `ValidTest123!` | Session-expiry testing |
| TD-09 | `load01@example.test` … `load20@example.test` | `ValidTest123!` | k6 load testing (one account per virtual user) |

### STLC-5: Test Environment Setup

#### Project Structure

```text
askiit/
├── client/                     # Next.js app + frontend tests
│   ├── src/app/signin/page.tsx
│   ├── __tests__/
│   │   └── signin.test.tsx     # Jest + RTL + MSW
│   ├── mocks/
│   │   ├── handlers.ts         # MSW request handlers
│   │   └── server.ts
│   ├── e2e/
│   │   └── login.spec.ts       # Playwright
│   ├── jest.config.ts
│   ├── jest.setup.ts
│   ├── playwright.config.ts
│   └── package.json
├── api-tests/                  # Jest + Supertest against FastAPI
│   ├── auth.api.test.ts
│   ├── jest.config.js
│   └── package.json
├── load-tests/
│   └── login.k6.js             # k6 script
└── server/                     # FastAPI app (system under test)
```

#### Frontend Unit and Component Tests (Jest)

Install dependencies:

```bash
cd client
npm install -D jest jest-fixed-jsdom @types/jest ts-node @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event msw jest-axe @types/jest-axe
```

`jest.config.ts`:

```ts
import type { Config } from 'jest';
import nextJest from 'next/jest.js';

const createJestConfig = nextJest({ dir: './' });

const config: Config = {
  testEnvironment: 'jest-fixed-jsdom', // jsdom with fetch/streams that MSW v2 needs
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  testPathIgnorePatterns: ['<rootDir>/e2e/'],
  moduleNameMapper: { '^@/(.*)$': '<rootDir>/src/$1' },
  coverageProvider: 'v8',
};

export default createJestConfig(config);
```

`jest.setup.ts`:

```ts
import '@testing-library/jest-dom';
import { server } from './mocks/server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

`mocks/handlers.ts` and `mocks/server.ts`:

```ts
// handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.post('*/auth/login', async ({ request }) => {
    const { email, password } = (await request.json()) as { email: string; password: string };
    if (email === 'valid@example.test' && password === 'ValidTest123!') {
      return HttpResponse.json({ access_token: 'test-token', token_type: 'bearer' });
    }
    return HttpResponse.json({ detail: 'Invalid email or password' }, { status: 401 });
  }),
];

// server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';
export const server = setupServer(...handlers);
```

Scripts in `client/package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "playwright test"
  }
}
```


#### Performance Tests (k6)

k6 scripts are written in JavaScript but run in k6's own engine, not Node.js, so k6 is installed as a standalone program rather than through npm:

```bash
# Windows
winget install k6 --source winget
# macOS
brew install k6
# Docker
docker pull grafana/k6
```

`load-tests/login.k6.js`:

```js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 20 },
    { duration: '1m', target: 20 },
    { duration: '30s', target: 0 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<1000'],
    http_req_failed: ['rate<0.01'],
    checks: ['rate>0.99'],
  },
};

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8000';

export default function () {
  const n = String(((__VU - 1) % 20) + 1).padStart(2, '0');
  const res = http.post(
    `${BASE_URL}/auth/login`,
    JSON.stringify({ email: `load${n}@example.test`, password: __ENV.TEST_PASSWORD }),
    { headers: { 'Content-Type': 'application/json' } },
  );
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

Run:

```bash
k6 run -e BASE_URL=http://localhost:8000 -e TEST_PASSWORD=ValidTest123! load-tests/login.k6.js
```

> **Note:** Rate limiting can block load-test traffic. Use the separate load accounts (TD-09) or raise the limit in the performance environment only, and verify rate limiting separately (NFTC-09).

### STLC-6: Test Execution and Defect Reporting

#### Test Execution Process

1. Run frontend unit and component tests: `npm test` (in `client/`).
2. Start the FastAPI test server and run API tests: `npx jest` (in `api-tests/`).
3. Run end-to-end and compatibility tests: `npx playwright test`.
4. Run the load test: `k6 run load-tests/login.k6.js`.
5. Perform manual checks (HTTPS, logs, readability).
6. Record actual results against expected results.
7. Document defects.
8. Retest fixed defects.
9. Run the full regression suite.

#### Defect Reporting

| Defect ID | Description | Severity | Status |
| --- | --- | --- | --- |
| BUG-01 | Login fails with valid credentials. | Critical | Example |
| BUG-02 | Password visibility toggle does not work. | Medium | Example |
| BUG-03 | Network error is not displayed. | High | Example |
| BUG-04 | Duplicate login requests are processed. | High | Example |
| BUG-05 | Invalid email format is accepted. | Medium | Example |

> **Note:** These are illustrative records, not confirmed defects. Only defects actually found during testing belong in the final report.

#### Retesting and Regression Testing

1. Re-run the originally failed test case.
2. Confirm the defect is resolved.
3. Run related test cases.
4. Run the full Jest and Playwright suites to confirm nothing else broke.
5. Update defect status and execution results.

### STLC-7: Test Closure

#### Exit Criteria

- [ ] All planned test cases executed or formally deferred.
- [ ] Critical and high-severity defects resolved or formally accepted.
- [ ] Fixed defects passed retesting.
- [ ] Regression testing completed.
- [ ] k6 thresholds passed.
- [ ] Functional and non-functional results documented.
- [ ] Remaining known issues reported.
- [ ] Final testing report prepared.

#### Final Deliverables

| Deliverable | Description |
| --- | --- |
| Requirement Analysis | Functional and non-functional requirements |
| Test Plan | Scope, strategy, tools and schedule |
| Test Scenarios | Identified testing scenarios |
| Test Cases | Functional and non-functional cases with traceability |
| Test Data | Synthetic authentication accounts |
| Test Execution Report | Actual results, Jest coverage, Playwright and k6 reports |
| Defect Report | Identified and tracked defects |
| Test Closure Report | Final testing assessment |
