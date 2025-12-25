# Booking API — Performance Tests 🔧

A concise collection of performance and stress tests for the Booking API using **Apache JMeter**. This repository contains test plans, generated reports, and screenshots to help reproduce and analyze system behavior under load.

## Table of contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Test suites](#test-suites)
  - [Load test](#load-test)
  - [Stress test](#stress-test)
- [Results summary](#results-summary)
- [How to reproduce](#how-to-reproduce)
- [Reports & artifacts](#reports--artifacts)
- [Recommendations](#recommendations)

---

## Overview
This project evaluates stability and capacity of the Booking API via JMeter-based Load and Stress tests. Use the artifacts in the `Reports/` folder for interactive analysis and plots.

## Prerequisites
- Apache JMeter (tested with v5.6.3)
- Java JRE/JDK v8+
- Optional: Excel (for the provided snapshot screenshots)

## Quick start
1. Open the test plan in JMeter: load `booking.jmx`.
2. Run non-GUI (recommended):

   jmeter -n -t booking.jmx -l results.jtl -e -o Reports

3. Open the generated dashboard: open `Reports/index.html` in your browser.

---

## Test suites

### Load test
Stability tests were executed for multiple durations (5, 10, 20 minutes) to validate steady-state behavior.

| Duration | Total Samples | Error Rate | Throughput |
|---:|---:|---:|---:|
| 5 minutes | 2,499 | 0.00% | 8.2/sec |
| 10 minutes | 5,001 | 0.06% | 8.2/sec |
| 20 minutes | 10,002 | 0.08% | 8.3/sec |

Snapshot: ./Screenshots/load_test_excel_ss.png

### Stress test
Gradually increased load to identify the system breakdown point (peak test used up to 15,000 concurrent users with a 600s ramp-up).

- Breakdown point observed at **15,000 users**
- Search Booking endpoint error rate reached **~0.35%** at peak
- Peak throughput observed: **73.7/sec**

Snapshot: ./Screenshots/stress_test_excel_ss.png

---

## Results summary
- Overall success rate under stress: **99.88%**
- Observed hotspot: **Search Booking** endpoint — recommend investigation and optimization.

## How to reproduce
1. Ensure prerequisites are installed (JMeter, Java).
2. From repo root run: `jmeter -n -t booking.jmx -l results.jtl -e -o Reports`.
3. Open `Reports/index.html` to review graphs and metrics.

## Reports & artifacts
- `Reports/` — generated JMeter dashboard (HTML + metrics)
- `JmeterLoadTest_SS/`, `JmeterStressTest_SS/` — screenshots and exported summaries
- `Screenshots/` — Excel snapshots and additional images

## Recommendations
- Investigate and optimize the Search Booking endpoint (queries, DB, caching).
- Rerun targeted stress tests after mitigations to validate improvements.

---