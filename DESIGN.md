## My Approach and Initial Work flows


## Problem

The existing dashboard displays 50 jobs across five clients.
Overdue and blocked tasks are difficult to identify because
most items have similar visual importance.

## Three User Questions

1. Which tasks require immediate attention based on
   their deadlines and priorities?

2. Which tasks are blocked, and who is responsible
   for them?

3. What work is pending for a particular client or
   production category?

## Proposed Approach

- Group tasks into Overdue, Due Today, Upcoming and Completed.
- Sort active tasks within each group by priority,
  deadline and status.
- Highlight blocked tasks with dedicated status indicators
  and a quick filter.
- Place completed tasks in a collapsible section.
- Allow filtering by client and production category.
- Preserve access to all task information.
- Support mobile and desktop layouts.
- Support light and dark themes.

## Data Considerations

The supplied dataset uses 20 November 2026 as its
reference date.

Production categories will be derived from the existing
task types.

Completion timestamps are unavailable, so completed
tasks will be ordered by descending due date.

## AI Assistance

I used ChatGPT to analyse the assignment requirements,
discuss design decisions and understand the starter code.