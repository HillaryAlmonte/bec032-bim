# 5D BIM – Quantity Takeoff & Budgeting

#### Objectives
- Generate quantities and cost data from BIM models so that students can automate takeoffs and reduce manual estimating work.
- Apply cost estimation logic to IFC model elements so that model components reflect real-world budgeting parameters.
- Link construction elements to cost codes and material specs so that quantity data supports procurement and project accounting workflows.

## Cost Codes
Unique identifiers used in budgeting systems (e.g., CSI MasterFormat, UNIFORMAT). Each building element should be linked to a code for material and labor tracking.

#### Cost Code Linking
Use consistent formatting (e.g., CSI format) for clean exports and integration with cost software (e.g., Bluebeam, CostX, Excel).

![s13_image](images/1.png)

## Material Takeoff
A quantity survey of all materials needed for a project, based directly on the model geometry and metadata.

![s13_image](images/2.png)

#### How to Estimate Costs
1. Extract quantities (e.g., 125m² wall area) 
2. Apply unit cost (e.g., ₱800/m²)
3. Calculate total (₱100,000)
4. Repeat for other materials

#### Comprehensive Construction Cost Factors
- Material cost is only one piece of the puzzle. A realistic budget must account for:
	- Labor: Hourly or daily wages, trade skill levels, and duration.
	- Equipment: Machine rentals (e.g., backhoes, bulldozers), fuel, and operator costs.
	- Logistics & Delivery: Hauling, transport, and site accessibility challenges.
	- Overhead: Site management, office trailers, safety gear (PPE), and temporary utilities.
	- Contingency: A safety buffer (typically 5% to 15%) for unexpected site conditions or design changes.
	- Taxes: Local taxes, such as the 12% Value Added Tax (VAT) in the Philippines.
	- Price Escalation & Inflation: Market price shifts over multi-month or multi-year schedules

## Hands-on Discussion

1. Create another tab named "Session-13" in the sheet used previously in Session 12.

![s13_image](images/3.png)

2. Add the project details on Column A and Column B
- Proj Title
	- Official name of the project
- Owner / Client
	- Person or company paying for and approving the project
- Site Location
	- The exact place where the project will be built. This matters for permits, delivery planning, and knowing the local environment.
- Building Type
	- The exact place where the project will be built. This matters for permits, delivery planning, and knowing the local environment.
- Lot Area
	- The total size of the land in square meters. Important for zoning, floor area ratio, and site planning.
- Gross Floor Area
	- The total floor space inside the building (all levels combined), measured from outer walls.
- No. of Storeys
	- How many floors the building has above ground.
- Currency
	- The money unit used for all costs in the project.
- Price Reference Date
	- The date when all cost data was last checked or updated. Construction prices change often, so this keeps estimates accurate.

![s13_image](images/4.png)

3. Create header for budgeting 

![s13_image](images/5.png)

4. Copy the TaskID, Phases, and Task Name from Session 11 tab.

![s13_image](images/6.png)

5. Add the following values for Site Clearing in Column G to Column K

![s13_image](images/7.png)

6. Add a formula for the Total Cost of each material

```
=IF(G2:G="","",ROUND(J2:J * K2:K, 2))
```

![s13_image](images/8.png)

7. Copy the formula and paste in succeeding rows to apply it for all materials listed

![s13_image](images/9.png)

8. Add the following values for Site Clearing in Column M

![s13_image](images/10.png)

9. Add the following values for the remaining tasks

![s13_image](images/11.png)

10. Add another row for the subtotal for each phase

```
=SUM(L2:L13)
````

![s13_image](images/12.png)
![s13_image](images/13.png)

## Mini-activity
Provide the budgeting data for the Excavation and Earthworks phase

![s13_image](images/14.png)
