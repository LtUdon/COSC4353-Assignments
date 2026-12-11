# Data Analysis Workflow Notes
## Workflow
You are given a dataset. Before doing any form of analysis ask yourself these questions:
- What is the problem?
- What can be done to fix it?

Ask questions where you can name the action.

**IRL Workflow**: \
Data Collection $\rightarrow$ Storage $\rightarrow$ Cleanup $\rightarrow$ Transformation $\rightarrow$ Analytics $\rightarrow$ Insights

## Database
The database you are given uses the following schema and data:
- **Schema**: `InstantiateDatabase.sql`
- **Data**: `SamplePopulation_6-4-26.sql`

The database showcases a mock volunteering site that has volunteers and moderators that create and assign themselves to specific tasks for events.

## Analysis
### Questions
#### Q1: Identify which events have the lowest assigned-to-total task ratio
- We want at least
  a $\frac{1}{4}^{th}$ of total tasks to have two or more people assigned to it.
##### "Assigned : Task Ratio" Query
```sql
with event_metric as(
    select
        e.id as "Event ID",
        e.name as "Event Name",
        count(vt.id) as "Volunteer Count",
        count(distinct t.id) as "Task Count",
        round(
            count(vt.id)::decimal / count(distinct t.id)::decimal,
            3
        ) as "Assigned : Task Ratio"
    from volunteer_task as vt
    inner join task as t on vt.task_id = t.id
    inner join event as e on t.event_id = e.id
    group by e.id
)
select
    "Event ID",
    "Event Name",
    "Volunteer Count",
    "Task Count",
    "Assigned : Task Ratio"
from event_metric
where "Assigned : Task Ratio" <= 1.25
order by "Assigned : Task Ratio", "Event ID";
```
Identifies the events that have the lowest *Assigned-To-Total Task Ratio*.

| Event ID | Event Name | Volunteer Count | Task Count | Assigned : Task Ratio |
| :--- | :--- | :--- | :--- | :--- |
| 65 | Community Tutoring Drive 4 | 4 | 4 | 1 |
| 12 | Senior Tech Help Desk | 5 | 4 | 1.25 |
| 43 | Winter Coat Collection 2 | 5 | 4 | 1.25 |
| 60 | Blood Drive 3 | 5 | 4 | 1.25 |
| 62 | Disaster Preparedness Drill 2 | 5 | 4 | 1.25 |
| 72 | Mobile Health Clinic 2 | 5 | 4 | 1.25 |

##### Q1 Analysis
- The *range* selected for focus were ratios between assigned tasks and all tasks that fell to 1.25 or below.
- The ratio within all events did not fall below 0 which suggests that at least one task is being assigned to one person.

#### Q2: Identify Possible Causes
- ✅ **Scheduling**
  - Both *volunteers* and *events* have days of availability and dates (that can be converted to days).
  - This can be used to identify the gaps in volunteer availabilities and event dates.
- ✅ **Skills**
  - Both *volunteers* and *tasks* have skills listed to help match.
  - This can be used to identify gaps in skill sets between the skills of the volunteers and the required skills to perform these tasks.
- ❌ **Locations**
  - Cannot be checked because the attribute is stored as string rather than a coordinate or geometry (PostGIS) datatype.