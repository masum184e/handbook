

# Unit Testing

8. Unit Testing vs Integration Testing vs System Testing
These are three important levels of software testing.
Feature	Unit Testing	Integration Testing	System Testing
Scope	Individual components	Multiple connected components	Entire application
Main objective	Verify individual functionality	Verify interactions	Verify complete system
Testing focus	Functions and methods	Interfaces and data flow	End-to-end behavior
Dependencies	Usually isolated	Real connected components	Complete system environment
Complexity	Low	Medium	High
Usually performed by	Developers	Developers and testers	QA testers

Practical example: Online shopping application
- Unit testing: Check whether the price calculation function calculates product prices correctly.
- Integration testing: Check whether the shopping cart correctly communicates with the payment service.
- System testing: Check whether a customer can successfully complete an entire purchase.

9. Advantages of Unit Testing
1. Detects software defects early.
2. Reduces the cost of fixing bugs.
3. Improves software reliability.
4. Makes debugging easier.
5. Supports safe code refactoring.
6. Improves code maintainability.
7. Helps prevent regression errors.
8. Provides confidence when introducing new features.
9. Encourages modular software design.
10. Supports automated testing in CI/CD pipelines.
10. Disadvantages and Limitations of Unit Testing
Despite its benefits, unit testing has some limitations.
1. Time-consuming: Writing and maintaining test cases requires additional development time.
2. Does not guarantee bug-free software: Passing unit tests does not mean the entire application is free from defects.
3. Limited scope: It does not necessarily detect problems involving interactions between multiple components.
4. Maintenance effort: Tests may need updates when application requirements change.
5. Mocking complexity: Excessive use of mocks can make tests complicated and may fail to represent real-world behavior.
6. Testing all possibilities is difficult: Applications can have many possible input combinations and execution paths.

11. What Is Code Coverage in Unit Testing?
Code coverage measures how much of the source code is executed when automated tests run.

For example, suppose a program contains 100 executable lines of code and unit tests execute 80 of them.
\[
\text{Code Coverage} =
\frac{\text{Executed Lines}}{\text{Total Executable Lines}}
\times 100
\]

\[
= \frac{80}{100}\times100=80\%
\]

Example: Code coverage
Coverage
80%



80 lines executed

20 lines not executed


Common types of code coverage include:
- Statement coverage: Measures executed statements.
- Branch coverage: Measures executed decision branches (true and false).
- Function coverage: Measures which functions have been called.
- Condition coverage: Measures whether individual Boolean conditions have evaluated to both true and false.
Important: 100% code coverage does not guarantee that the tests are effective or that the application is defect-free.

12. Best Practices for Writing Unit Tests
For effective unit testing, developers should follow these practices:
1. Write small, independent test cases.
2. Test one specific behavior at a time.
3. Use meaningful test names.
4. Include valid and invalid inputs.
5. Test boundary conditions.
6. Avoid unnecessary dependencies.
7. Use mocks when external dependencies need isolation.
8. Keep tests repeatable and deterministic.
9. Automate test execution.
10. Run tests whenever code changes.
11. Test expected exceptions.
12. Avoid testing implementation details when behavior is what matters.

13. Real-World Example: Login Functionality
Consider a login system that accepts a username and password.

The login function should:
- Allow login with valid credentials.
- Reject an incorrect password.
- Reject an unknown username.
- Reject empty username and password fields.
- Handle invalid input appropriately.
Possible unit test cases:
Test case	Input	Expected result
Valid login	Correct username and password	Login successful
Invalid password	Correct username, wrong password	Login rejected
Unknown user	Unregistered username	Login rejected
Empty username	Blank username	Validation error
Empty password	Blank password	Validation error

This is a practical example of how unit testing improves the reliability of a real-world software application.

# Performance Testing
## **7. Real-Time Example of Performance Testing**

Let's consider an online shopping application.

**Application:** E-commerce website.

**Business requirement:** The application should support 5,000 concurrent users.

**Expected performance requirements:**

| Parameter            | Expected result |
| -------------------- | --------------- |
| Concurrent users     | 5,000           |
| Login response time  | Below 2 seconds |
| Search response time | Below 3 seconds |
| Add to cart          | Below 2 seconds |
| Checkout             | Below 4 seconds |
| Error rate           | Below 1%        |
| Test duration        | 60 minutes      |

*These are illustrative targets, not universal performance standards.*

### **Scenario 1: Load Testing**

- Start with 500 users.
- Increase to 1,000 users.
- Increase to 2,500 users.
- Increase to 5,000 users.
- Maintain the expected load.
- Monitor response time and throughput.

**Expected result:** The application should meet the defined performance requirements at 5,000 concurrent users.

### **Scenario 2: Stress Testing**

- Start with 1,000 users.
- Increase to 3,000 users.
- Increase to 5,000 users.
- Increase to 7,000 users.
- Increase to 10,000 users.

**Expected result:** Identify the maximum sustainable capacity and determine how the application behaves when overloaded.

### **Scenario 3: Spike Testing**

- Run 1,000 users.
- Suddenly increase to 8,000 users.
- Observe application behavior.
- Reduce users back to 1,000.
- Verify recovery.

**Expected result:** The application should handle sudden traffic changes gracefully and recover without persistent issues.

### **Scenario 4: Endurance Testing**

- Run 2,000 concurrent users.
- Continue execution for 24 hours.
- Monitor CPU and memory.
- Monitor database connections.
- Check response-time trends.

**Expected result:** The application should remain stable without memory leaks or progressive performance degradation.

## **8. Performance Testing Using JMeter**

Apache JMeter is one of the most commonly used tools for performance testing.

[How to Use JMeter?](https://images.openai.com/static-rsc-4/LDtQXKaqyPSEpInZGInAvNwF53y0NgGC1LR4WD-M4qyN0uVenqvBcnJLCZ0stj8qF4t8feEPrG4CzWYqyS1vqqRhyvPl-Ytz_ib1pAFmD1VDDVGxdUKoXJiai9UmI7vROJHcdUNmWvAyvkYR4VkdLtwzu7KwO_DMcg1XM5rXxas?purpose=inline)

[Performance Testing with JMeter: Guide & Best Practices](https://images.openai.com/static-rsc-4/bGk6iJJ-lHtccfmXpNXro6T_kL4jgxs-pQSp9Mkzt0oIQyVC7NN14X73Lov-BA1sMlhHfV3Xesccqv50uN77ds_5G9dndRjKZ3w0Y-SN7LwfeO6l155KeXtu5xAQjWVmZdhtE5qVhbzqZZcMiBAYCyGNO5CoTcy3dQHdfToMySQ?purpose=inline)

[Load Testing with JMeter: Part 1 - Getting Started | Lincoln Loop](https://images.openai.com/static-rsc-4/9iPM0vrr0B_xYC0z7Yp4EsH8ZfIhxDfUDAKjirLECbxpqlKYxkyPdV7mPUFbNzS0KK2nCiaLCMTfCY1VzaNn9NLhqbaMzfHHVS6t1sSQz8UpOMgJfm68LUlTOcm1qM1Su8bQyRCNdAoEeyomc9FnuXhPfEIKa2DIUrFRDlbI0jo?purpose=inline)

6

### **Step 1: Install JMeter**

Download and install Apache JMeter and ensure a compatible Java runtime is available.

### **Step 2: Create a Test Plan**

Open JMeter and create a new Test Plan.

### **Step 3: Add a Thread Group**

Right-click Test Plan:

Test Plan → Add → Threads (Users) → Thread Group.

Configure:

| Configuration     | Example    |
| ----------------- | ---------- |
| Number of Threads | 100        |
| Ramp-up Period    | 60 seconds |
| Loop Count        | 10         |

Explanation:

- Number of Threads: Simulates 100 virtual users.
- Ramp-up Period: Starts the 100 users over 60 seconds.
- Loop Count: Each virtual user executes the scenario 10 times.

### **Step 4: Add HTTP Request**

Right-click Thread Group:

Add → Sampler → HTTP Request.

Configure:

- Protocol: HTTPS
- Server Name: example.com
- Method: GET
- Path: /products

### **Step 5: Add Listeners**

Add listeners such as:

- Summary Report.
- Aggregate Report.
- View Results Tree (primarily for debugging).
- Response Time Graph.

### **Step 6: Execute the Test**

Run the test and observe the performance metrics.

### **Step 7: Analyze the Results**

Check:

- Average response time.
- Median response time.
- 90th percentile response time.
- 95th percentile response time.
- 99th percentile response time.
- Throughput.
- Error percentage.

## **9. Important Performance Testing Metrics**

| Metric                | Meaning                                    |
| --------------------- | ------------------------------------------ |
| Average Response Time | Average time taken to respond              |
| Minimum Response Time | Lowest recorded response time              |
| Maximum Response Time | Highest recorded response time             |
| 90th Percentile       | 90% of requests completed within this time |
| 95th Percentile       | 95% of requests completed within this time |
| 99th Percentile       | 99% of requests completed within this time |
| Throughput            | Requests processed per second              |
| Error Percentage      | Percentage of failed requests              |
| CPU Utilization       | CPU consumption                            |
| Memory Utilization    | Memory consumption                         |
| Network Utilization   | Network bandwidth consumption              |

### **Understanding Percentile**

Suppose 1,000 requests are executed.

| Percentile | Response time |
| ---------- | ------------- |
| P50        | 200 ms        |
| P90        | 500 ms        |
| P95        | 800 ms        |
| P99        | 1,500 ms      |

This means:

- 50% of requests completed within 200 ms.
- 90% completed within 500 ms.
- 95% completed within 800 ms.
- 99% completed within 1,500 ms.

Percentiles are especially useful because averages can hide slow requests.

## **10. What is a Performance Bottleneck?**

A performance bottleneck is a component or resource that limits the overall performance of an application.

Common bottlenecks include:

| Component            | Possible bottleneck        |
| -------------------- | -------------------------- |
| Application          | Inefficient code           |
| Database             | Slow SQL queries           |
| CPU                  | High CPU utilization       |
| Memory               | Memory leaks               |
| Network              | High latency               |
| Server               | Insufficient capacity      |
| API                  | Slow external service      |
| Database connections | Connection pool exhaustion |

**Example:**

During a load test:

- CPU utilization = 35%.
- Memory utilization = 50%.
- Database CPU = 95%.
- Response time increases from 1 second to 8 seconds.

The database may be the bottleneck.

The performance engineer should investigate slow queries, indexing, locking, connection pools, and database execution plans.

## **11. Performance Testing vs Load Testing**

This is a common interview question.

| Performance Testing                                            | Load Testing                                                |
| -------------------------------------------------------------- | ----------------------------------------------------------- |
| Broad testing category                                         | Specific type of performance testing                        |
| Evaluates overall system performance                           | Evaluates performance under expected load                   |
| Includes load, stress, spike, endurance, etc.                  | Focuses on workload and user concurrency                    |
| Checks speed, stability, scalability, and resource utilization | Checks response time, throughput, and error rate under load |

**Remember:** Load testing is a subset of performance testing.

## Common Challenges in Performance Testing**

1. **Test environment mismatch:** The test environment may have different infrastructure from production.
2. **Test data management:** Generating realistic and sufficient test data can be difficult.
3. **Script correlation:** Dynamic values such as session IDs and authentication tokens must be handled correctly.
4. **Parameterization:** Different virtual users should use appropriate user accounts and input data.
5. **Resource monitoring:** Identifying the actual bottleneck requires monitoring across application, database, and infrastructure layers.
6. **Network limitations:** Load generators may become bottlenecks themselves.
7. **Third-party dependencies:** External APIs may affect application response time.
8. **Unrealistic workloads:** Poorly designed test scenarios may not represent real user behavior.

## Performance Testing Interview Questions


<details>
<summary>What is performance testing?</summary>

Performance testing is a type of software testing used to evaluate the speed, responsiveness, stability, scalability, and reliability of an application under a specific workload. It helps identify performance bottlenecks and ensures that the application performs efficiently under normal and peak load conditions.

</details>

<details>
<summary>What is the difference between load testing and stress testing?</summary>

**Load Testing:** Load testing checks how an application performs under expected user loads. It helps determine whether the system can handle normal and peak traffic efficiently.

**Stress Testing:** Stress testing checks how an application behaves beyond its normal operating limits. It helps identify the breaking point of the system and how it recovers from failure.

**Example:**
- Load Testing: Testing an application with 1,000 concurrent users.
- Stress Testing: Gradually increasing users beyond 1,000 to see when the application starts failing.

</details>

<details>
<summary>What is ramp-up time in JMeter?</summary>

Ramp-up time is the time JMeter takes to start all the configured virtual users (threads).

**Example:** If the number of threads is 100 and the ramp-up time is 50 seconds, JMeter will start approximately 2 users per second.

**Formula:**

Users per second = Total Threads / Ramp-up Time

</details>

<details>
<summary>What is throughput?</summary>

Throughput is the number of requests or transactions processed by a system within a specific period of time.

It is generally measured in requests per second (RPS) or transactions per second (TPS).

**Example:** If an application processes 500 requests in 10 seconds, its throughput is 50 requests per second.

Higher throughput generally indicates that the system can process more requests efficiently, depending on response time and error rate.

</details>

<details>
<summary>What is correlation?</summary>

Correlation is the process of capturing dynamic values from a server response and using them in subsequent requests during performance testing.

It is commonly used when working with dynamic values such as:
- Session IDs
- Authentication tokens
- CSRF tokens
- Dynamic user IDs

**Example:** If a server generates a new session ID for every login, we need to extract that session ID from the response and pass it to the next request.

In JMeter, correlation can be performed using Regular Expression Extractor, JSON Extractor, and CSS Selector Extractor.

</details>

<details>
<summary>What is parameterization?</summary>

Parameterization is the process of replacing hardcoded test data with dynamic or external data during test execution.

It helps simulate multiple users using different test data.

**Example:** Instead of using the same username and password for every virtual user, we can use different usernames and passwords from a CSV file.

In JMeter, parameterization can be done using CSV Data Set Config.

</details>

<details>
<summary>What is a bottleneck?</summary>

A bottleneck is a point in an application or system that limits its overall performance.

It occurs when a particular resource cannot handle the workload efficiently, resulting in increased response time or reduced throughput.

**Common examples:**
- High CPU utilization
- Insufficient memory
- Slow database queries
- Network latency
- Limited server resources

Performance testing helps identify bottlenecks so they can be optimized.

</details>

<details>
<summary>What is the difference between average response time and percentile response time?</summary>

**Average Response Time:** It is the total response time of all requests divided by the total number of requests.

**Percentile Response Time:** It indicates the response time within which a specific percentage of requests are completed.

**Example:**
- Average Response Time: 2 seconds.
- 90th Percentile (P90): 4 seconds.

This means 90% of requests completed within 4 seconds, while the remaining 10% took longer.

Percentile response time helps understand the experience of slower requests that averages may hide.

</details>

<details>
<summary>What is endurance testing?</summary>

Endurance testing, also known as soak testing, is a type of performance testing used to evaluate how an application performs under a continuous workload for an extended period.

It helps identify issues that may occur over time.

**Common issues identified:**
- Memory leaks
- Resource leaks
- Performance degradation
- Database connection issues
- System instability

**Example:** Running an application with 500 concurrent users continuously for 24 hours to check its stability.

</details>

<details>
<summary>What is the purpose of a baseline test?</summary>

A baseline test is performed to measure the initial performance of an application under a specific workload.

It provides a reference point for comparing future performance test results.

**Purpose of baseline testing:**
- Understand the application's initial performance.
- Measure response time and throughput.
- Identify initial performance issues.
- Compare performance before and after changes.
- Evaluate the impact of code or infrastructure updates.

**Example:** First, run a performance test with 100 users and record the response time. After application optimization, run the same test again and compare the results.

</details>




# NF Testing
## Reliability Testing

Reliability testing checks whether an application performs its intended operations consistently without failure over a specified period.

**Objectives**

- Verify system stability.
- Identify unexpected failures.
- Check recovery mechanisms.
- Evaluate failure frequency.
- Ensure consistent operation.

**Example**

Suppose a banking application runs continuously for 72 hours.

The tester verifies:

- No unexpected crashes.
- No transaction failures caused by application instability.
- No data corruption.
- No unexpected service interruptions.

**Important reliability metrics**

| Metric       | Meaning                                      |
| ------------ | -------------------------------------------- |
| MTBF         | Mean Time Between Failures                   |
| MTTR         | Mean Time To Repair                          |
| Failure rate | Frequency of failures                        |
| Availability | Percentage of time the system is operational |

**MTBF formula:**

$$ MTBF = \frac{\text{Total Operating Time}}{\text{Number of Failures}} $$

**Availability formula:**

$$ Availability = \frac{MTBF}{MTBF+MTTR}\times100 $$

## **3.6 Recovery Testing**

Recovery testing checks whether an application can recover from unexpected failures and restore normal operations.

### **Objectives**

- Verify backup and restoration.
- Check disaster recovery procedures.
- Ensure data integrity.
- Verify recovery time.
- Check system behavior after failures.

### **Example**

Suppose a database server suddenly crashes.

The tester checks:

1. Whether the application detects the failure.
2. Whether backup systems are available.
3. Whether the database can be restored.
4. Whether transactions are recovered correctly.
5. Whether the application resumes normal operations.

### **Important recovery concepts**

- **RTO (Recovery Time Objective):** Maximum acceptable time to restore a service.
- **RPO (Recovery Point Objective):** Maximum acceptable amount of data loss, measured in time.

Example:

- RTO = 2 hours.
- RPO = 15 minutes.

This means the service should be restored within 2 hours, and data loss should not exceed the equivalent of 15 minutes of changes.

## **3.7 Scalability Testing**

Scalability testing evaluates whether an application can handle increasing numbers of users, transactions, or data volumes without unacceptable performance degradation.

### **Example**

An application currently supports 1,000 concurrent users.

The business expects 20,000 users next year.

The tester evaluates whether increasing infrastructure resources allows the application to handle the expected growth.

### **Types**

- Vertical scaling: Increasing the resources of an existing server.
- Horizontal scaling: Adding more servers or instances.

## **3.8 Installation Testing**

Installation testing verifies whether an application can be installed, upgraded, configured, and uninstalled correctly.

### **Test scenarios**

- Fresh installation.
- Upgrade from an older version.
- Reinstallation.
- Uninstallation.
- Installation with insufficient disk space.
- Installation with missing dependencies.
- Installation on supported operating systems.

### **Example**

A tester installs a desktop application on Windows 11 and verifies:

- Installation completes successfully.
- Required files are created.
- Shortcuts are available.
- Application launches correctly.
- Uninstallation removes the application properly.

## **3.9 Accessibility Testing**

Accessibility testing checks whether people with disabilities can use the application effectively.

It evaluates compliance with accessibility guidelines such as WCAG.

### **Important checks**

- Keyboard navigation.
- Screen reader compatibility.
- Text contrast.
- Image alternative text.
- Captions for videos.
- Proper form labels.
- Focus visibility.
- Accessible error messages.

### **Example**

A visually impaired user uses a screen reader to navigate a registration form.

The tester verifies that the screen reader correctly identifies:

- Username field.
- Password field.
- Submit button.
- Validation errors.

## **3.10 Maintainability Testing**

Maintainability testing evaluates how easily a software system can be modified, debugged, updated, and enhanced.

### **Example**

A developer needs to add a new payment method to an e-commerce application.

The tester or engineering team evaluates whether the existing architecture supports the change without introducing widespread defects.

Important considerations:

- Code modularity.
- Documentation.
- Logging.
- Ease of debugging.
- Change impact.
- Regression risk.