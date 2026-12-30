# Workload Model: Restful-Booker

## 1. Basis

Restful-Booker is a demo application with no real users, traffic logs or service level agreement. All numbers in this document are assumptions made for this project. They were set before any test run.

## 2. User flows

| Group | Share | Steps |
|---|---|---|
| Browse | 70% | GET /booking, then GET /booking/:id |
| Manage | 30% | POST /auth, POST /booking, GET /booking/:id, PUT /booking/:id, PATCH /booking/:id, DELETE /booking/:id |

The split assumes that more people look at bookings than change them. It applies to every scenario.

Each user waits a random 1 to 3 seconds between requests.

Every Manage iteration deletes the booking it created, so the amount of data stays about the same during a run.

Browse users only read the 10 bookings that exist when the application starts, so they never ask for a booking that a Manage user has just deleted.

## 3. Scenarios

| Scenario | Virtual users (Browse + Manage) | Duration |
|---|---|---|
| Smoke | 2 (1 + 1) | 1 minute |
| Normal load | 50 (35 + 15) | 1 minute ramp-up, 5 minutes steady |
| Peak load | 100 (70 + 30) | 1 minute ramp-up, 5 minutes steady |
| Stress | 200, 400, 600, 800, 1000 | 2 minutes per step, ramp-up included |

Stress steps follow each other without a break, keeping the 70/30 split.

## 4. Thresholds

| Scenario | Criteria |
|---|---|
| Smoke | Error rate is 0% |
| Normal load | Error rate below 1% and 95th percentile below 500 ms |
| Peak load | Error rate below 1% and 95th percentile below 500 ms |
| Stress | No pass or fail. The breaking point is the first step with an error rate of 5% or more, or a 95th percentile above 2 seconds |

Response time and error rate are measured over all requests together. A request is an error when its status code or content is not the expected one.

If the application stops responding, this is recorded, together with whether it recovers without a restart. If no step reaches the breaking point, the report says that it was not found within the tested range.

## 5. Limitations

- The results do not show that the application can serve real users
- Behaviour with a large amount of data is not tested
- JMeter and the application share one machine