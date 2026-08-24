# LabReserve Campus SaaS Product Strategy

Independent product case study for the implemented [LabReserve application](https://github.com/propixx/LabReserve).

## 1. Objective

Reduce the coordination cost of discovering, reserving, approving, and maintaining shared laboratory equipment on a university campus.

## 2. Existing implementation

The application implements equipment discovery, conflict-aware reservations, approval and cancellation workflows, maintenance tickets, role authorization, file validation, and automated tests. Adoption and impact metrics have not yet been measured.

## 3. Users and pain-point hypotheses

| User | Goal | Friction hypothesis |
|---|---|---|
| Student or researcher | Reserve suitable equipment | Availability and eligibility are fragmented |
| Laboratory manager | Control safe, fair access | Requests require manual conflict and policy checks |
| Administrator | Maintain reliable inventory | Fault status and booking availability become inconsistent |

## 4. Booking funnel

1. Discover appropriate equipment.
2. Verify eligibility and operating status.
3. Find an available interval.
4. Submit a purpose and reservation request.
5. Receive approval, rejection, or a requested change.
6. Use equipment and report maintenance issues.

## 5. Prioritization

| Capability | User value | Operational value | Complexity | Decision |
|---|---:|---:|---:|---|
| Availability and overlap prevention | High | High | Medium | Implemented core |
| Approval and cancellation workflow | High | High | Medium | Implemented core |
| Maintenance blocking | High | High | Medium | Implemented core |
| Notifications and reminders | Medium | High | Medium | Next |
| Waitlist and auto-promotion | Medium | Medium | Medium | Validate next |
| Usage analytics | Medium | High | Low | Pilot requirement |

## 6. Metrics

- North-star candidate: successful equipment sessions per active laboratory.
- Activation: first approved reservation.
- Funnel: search-to-request and request-to-approval conversion.
- Efficiency: median approval time and administrator touches per booking.
- Utilization: bookable hours used by equipment category.
- Guardrails: conflicts, no-shows, cancellations, and maintenance-related failures.

## 7. Pilot plan

1. Select one laboratory with repeat bookings and a willing manager.
2. Import a small equipment catalogue and operating constraints.
3. Run the digital workflow alongside the existing process for two weeks.
4. Compare completion time, conflicts, cancellations, and administrative effort.
5. Resolve policy gaps before onboarding additional laboratories.

## 8. Outcome of the case

This case connects the implemented system to explicit users, a measurable funnel, a prioritization framework, and a low-risk campus rollout plan without inventing adoption results.

