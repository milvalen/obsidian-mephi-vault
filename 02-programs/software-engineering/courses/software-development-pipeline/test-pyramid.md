---
title: "The test pyramid and smoke tests"
type: lecture
program: software-engineering
course: Fundamentals of the Software Development Pipeline
status: draft
created: 2026-12-27
updated: 2026-12-27
---
# The test pyramid and smoke tests

[Course](software-development-pipeline.md) · [Waterfall](waterfall.md) · [Lesson source](../../../../05-sources/sources.md#testing-module-lesson-1)

This is lesson 1 of the testing module. The lecture date is unknown.

## How to select a test

Start with the defect that you want to find. Select the smallest test that can show that defect.

| Test | Question about an order | What the test cannot prove |
| --- | --- | --- |
| Unit | Does a 10% discount reduce 100 to 90? | The service can save the order. |
| Integration | Does a request create a record with the correct customer and amount? | The user can complete the purchase in a browser. |
| End-to-end (E2E) | Can a customer place an order and see it in the order history? | Every discount rule works for every input. |
| Smoke | After deployment, can the service respond to a basic request? | Every business operation works. |

The first three names describe scope. A smoke test describes a purpose. A short purchase scenario can serve as both an E2E test and a smoke test.

## Skills for assessed work

- **Select the scope.** If the discount is wrong, test the calculation first. If the stored amount is wrong, check the connection to the database.
- **Plan continuous integration (CI).** Run fast checks early. After deployment, check basic functions before a long series of tests.
- **Identify missing coverage.** An hourglass has many unit and E2E tests but few integration tests. Add a check where two components exchange data.
- **Reduce repeated work.** An inverted pyramid has too many broad tests. Move repeated calculations to unit tests and retain critical user journeys.

## Checked examples

On 2026-12-27 the agent ran six unit tests in [Transfer Time](https://github.com/milvalen/transfer-time/tree/v1.1.0). All six passed.
The tests call the calculation directly. They cannot detect an incorrect container start command.

The agent then ran the published image with arguments 500 and 100. The output was `Transfer time: 40 s`.
The calculation is 500 MB × 8 bits per byte ÷ 100 Mbit/s = 40 s. This smoke test also covers the complete command-line path for one input.

## Source corrections

| Lesson example | Limit or correction |
| --- | --- |
| Search the response for `UP`. | In Java, `{"status":"DOWN","detail":"BACKUP"}` passed the substring check in JShell. Check the HTTP status and compare the top-level status field with `UP`. |
| Check that the database contains one order. | An existing order can make the count misleading. Retrieve the new order by its identifier and check its fields. |
| Use a browser for E2E tests. | A complete workflow can also use an API or a command line. The interface alone does not determine scope. |
| Use the stated test times to classify tests. | The times are examples. Measure the project before you set time limits. |

The supplied Spring examples lack the application code and database configuration. The agent did not run them.

## Recall questions

1. Why can a unit test pass when the application cannot start?
2. Which test can detect a mismatch between an order and its stored record?
3. When can one test serve two purposes?
4. Which test is missing from an hourglass?

## Further reading

[The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) explains how to distribute checks across levels.
