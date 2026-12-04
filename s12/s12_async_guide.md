# 4D BIM – Time Simulation and Workflow Optimization

#### Objectives
- Simulate full construction workflows so that students can visualize project progress dynamically across time.
- Analyze sequencing for efficiency and risk reduction so that critical delays and bottlenecks can be identified early and corrected
- Introduce project timeline optimization using BIM so that students can plan and adjust schedules with spatial and time awareness.

## Construction Phase Simulation
A time-based visualization showing how a project physically evolves day by day, week by week, or phase by phase. Combines model elements with schedule dates (Start Date, End Date, Duration)

#### Workflow Overview
1. Prepare IFC model
	- Clean structure with proper building elements
2. Define construction phases
	- Foundation, framing, MEP, interiors, finishes
3. Link model parts to timeline
	- Set Start and End dates per element or group
4. Simulate
	- Animate or sequence view changes over time

#### Simulation Helps Detect
- Resource conflicts
- Unrealistic overlap of tasks
- Sequencing errors (e.g., finishing before structure)

## Critical Path Method (CPM)
The longest sequence of dependent tasks in a project
Any delay along the critical path delays the entire project

#### How to Find the Critical Path Using BIM
1. Break down model into tasks 
	- e.g., pour foundation, erect columns, install windows
2. Assign task durations 
	- e.g., Foundation = 10 days, Framing = 15 days
3. Link task dependencies
	- e.g., cannot install windows before walls are up
4. Analyze sequences
	- Identify which tasks have zero float (critical path items)

#### Why It Matters
- Focus project management on the tasks that must stay on schedule
- Prioritize resource allocation to critical activities
- Reduce idle time and risk of project overruns

## Hands-on Discussion

1. Create another tab named "Session-12" in the sheet used previously in Session 11.

![s12_image](images/1.png)

2. Create a header that will be used to identify the data we will add later.

![s12_image](images/2.png)

3. Add a formula to automatically add an ID for every task we will add later.

```
=ARRAYFORMULA(IF (B2:B="", "", CHAR(64 + MATCH(ROW(B2:B), FILTER(ROW(B2:B), B2:B<>""), 0))))
```

![s12_image](images/3.png)

4. Add the description per task in Column B

![s12_image](images/4.png)

5. Add the duration per task in Column C
- This is the number of days to accomplish the task

![s12_image](images/5.png)

6. Add the predecessor in Column D
- This is the pre-requisite task to start the next task

![s12_image](images/6.png)

7. Add more headers to compute for the float and stack

![s12_image](images/7.png)

8. Add a formula to calculate Earliest Start (ES) 
- It is the earliest the task can begin, based on the finish of its predecessor.

```
=IF(B2="","",IF(D2="",0,MAX(IFNA(VLOOKUP(SPLIT(REGEXREPLACE(UPPER(D2),"[^A-Z]+",","),","),{ $A$2:INDEX($A:$A,ROW()-1), $F$2:INDEX($F:$F,ROW()-1) },2,FALSE),0))))
```

![s12_image](images/8.png)

9. Copy the formula and paste in succeeding rows to apply it for all listed tasks

![s12_image](images/9.png)

10. Add a formula to calculate the Earliest Finish (EF)
- It is the earliest the task can finish, based on the duration.
- Note: If there'an error for Circular Dependency, go to File -> Settings -> Calculation -> Iterative Calculation -> On -> Save Settings

```
=IF(B2="","", E2 + C2)
````

![s12_image](images/10.png)

11. Copy the formula and paste in succeeding rows to apply it for all listed tasks

![s12_image](images/11.png)

12. Copy the values for Latest Start (LS)

![s12_image](images/12.png)

13. Add a formula to calculate the Latest Finish (LF)
- It is the latest the task can finish without delaying the project.

```
=IF(B2="","", H2 + C2)
```

![s12_image](images/13.png)

14. Copy the formula and paste in succeeding rows to apply it for all listed tasks

![s12_image](images/14.png)

15. Add a formula to compute the float value for each task
- It shows how many days you can delay a task without affecting the project completion. 
- If the float is 0, it’s part of the critical path.

```
=IF(B2="","", G2 - F2)
```

![s12_image](images/15.png)

16. Copy the formula and paste in succeeding rows to apply it for all listed tasks

![s12_image](images/16.png)

17. Add a formula to check if a task is critical
- "Yes" means the task is critical and must be completed on time.
- "No" means the task has some flexibility.

```
=IF(B2="","", IF(I2 = 0, "Yes", "No"))
```

![s12_image](images/17.png)

18. Copy the formula and paste in succeeding rows to apply it for all listed tasks

![s12_image](images/18.png)

## Mini-activity
Compute for the float value and identify if the tasks are critical

![s12_image](images/19.png)
