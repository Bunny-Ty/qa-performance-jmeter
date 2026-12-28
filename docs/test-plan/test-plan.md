# Performance Test Plan: Restful-Booker

Status: Draft

## 1. Objective

Measure how the booking API behaves under expected load and find the point where it degrades.

Functional behaviour of this API was tested in a separate project ([qa-api-postman](https://github.com/Bunny-Ty/qa-api-postman)). This plan covers performance only.

## 2. System under test

- Application: [Restful-Booker](https://github.com/mwinteringham/restful-booker), commit `619d03162c050baae7d22fdcf983a22f9da6faed`
- Runtime: Node.js 24, one Docker container, port 3001, no CPU or memory limit set
- Data: kept in memory and reset when the container restarts

## 3. Scope

| Method | Endpoint | Purpose | Success status |
|---|---|---|---|
| GET | /ping | Health check | 201 |
| POST | /auth | Get a token | 200 |
| GET | /booking | List booking IDs | 200 |
| GET | /booking/:id | Read a booking | 200 |
| POST | /booking | Create a booking | 200 |
| PUT | /booking/:id | Replace a booking | 200 |
| PATCH | /booking/:id | Update part of a booking | 200 |
| DELETE | /booking/:id | Delete a booking | 201 |

`/ping` is used only to check that the application is up before a run.

`/auth` returns 200 even when the login fails, so the test must also check that the response contains a token.

Out of scope: functional and security testing, network latency, any publicly hosted instance.

## 4. Test types

| Type | Goal | Where it runs |
|---|---|---|
| Smoke | Check that the script and the application work with one user per group | Local and CI |
| Load | Measure behaviour under expected load | Local and CI |
| Stress | Increase users until response time or errors become unacceptable | Local only |

The workload model, scenarios and thresholds are defined in the [workload model](workload-model.md).

## 5. Metrics

- Response time: average, median, 90th, 95th and 99th percentile
- Throughput: requests per second
- Error rate
- Container CPU and memory, from `docker stats`

## 6. Environment and tools

- Apache JMeter 5.6.3, Java 23.0.1
- Windows 10, 30 GB RAM, Docker Desktop
- CI: GitHub Actions

JMeter and the application run on the same machine and share its resources. The results describe this setup and are not a capacity figure for production.

## 7. Test data and safety

- Only fake booking data, and only valid values
- Login uses the public demo account of the application
- Requests are sent only to `localhost` or `127.0.0.1`

## 8. Entry and exit criteria

Entry:

- `/ping` returns 201
- The smoke test passes with no errors

Exit:

- Load and stress tests have run and their results are recorded
- Findings are written in a report

## 9. Risks

| Risk | Handling |
|---|---|
| Data grows during a run and slows down the list endpoint | Restart the container before each run |
| JMeter itself becomes the bottleneck | Run in non-GUI mode and watch its CPU use |
| Results differ between runs | Run under the same conditions and close heavy applications |
| CI machines differ from the local machine | Compare results only within the same environment |

## 10. Deliverables

- JMeter test plan and test data
- HTML report published on GitHub Pages
- Findings report
- README