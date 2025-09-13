# JMeter Performance Test Plan - SauceDemo

This repository contains instructions to create and run a basic JMeter performance test plan for **https://www.saucedemo.com/**. The test plan simulates multiple users accessing the site and generates an HTML report with results.

---

## Test Plan Overview

**Goal:** Simulate 100 total visits to the SauceDemo homepage.

**Configuration:**

- **Thread Group**
  - Number of Threads (Users): 50
  - Loop Count: 10
  - Total Visits: 50 * 10 = 500 (can adjust according to your needs)

- **HTTP Request Defaults**
  - Server Name or IP: `www.saucedemo.com`
  - Protocol: `https`

- **HTTP Request**
  - Method: GET
  - Path: `/`

- **Listeners**
  - Use appropriate listeners for results (e.g., **View Results Tree**, **Summary Report**, **Aggregate Report**)

---

## Steps to Run the Test

1. **Open JMeter** and create a new Test Plan.
2. **Add a Thread Group**
   - Right-click Test Plan → Add → Threads (Users) → Thread Group
   - Set **Number of Threads** = 50
   - Set **Loop Count** = 10
3. **Add HTTP Request Defaults**
   - Right-click Thread Group → Add → Config Element → HTTP Request Defaults
   - Set **Server Name** = `www.saucedemo.com`
   - Set **Protocol** = `https`
4. **Add HTTP Request Sampler**
   - Right-click Thread Group → Add → Sampler → HTTP Request
   - Set **Method** = GET
   - Set **Path** = `/`
5. **Add Listeners**
   - Right-click Thread Group → Add → Listener → Choose listeners (e.g., View Results Tree, Summary Report)
6. **Run the Test**
   - Click the **Start** button (green triangle) in JMeter.
   - Observe results in the listeners.
   - Take a **screenshot** of the result.
7. **Save Test Results**
   - File → Save Test Plan As → Choose folder
   - Export listener data if needed
8. **Generate HTML Report**
   - Use JMeter HTML report generation:
     ```bash
     jmeter -n -t testplan.jmx -l result.jtl -e -o /path/to/html-report
     ```
   - Open the generated HTML folder in a browser to view results.

---

## Notes

- Adjust **Thread Group** parameters according to the testing scenario.
- Ensure JMeter is properly installed and Java is configured.
- HTML report provides a detailed performance overview including response times, throughput, and errors.

---

## References

- [JMeter Tutorial - Guru99](https://www.guru99.com/jmeter.html)
- [YouTube - JMeter HTML Report Tutorial](https://www.youtube.com/results?search_query=jmeter+html+report+generation)

---

**Author:** Ashik Ahmed  
**Date:** 2025-09-14
