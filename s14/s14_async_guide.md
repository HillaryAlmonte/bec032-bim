# 5D BIM – Budgeting and Value Engineering

#### Objectives
- Perform budgeting analysis and cost planning using BIM models so that students can manage construction costs accurately and support financial forecasting
- Understand value engineering principles and how they influence design decisions so that design changes can balance project quality, performance, and cost efficiently
-  Develop skills in quantity takeoff and cost impact evaluation so that modeling and budgeting decisions are integrated early in the project

## Advanced Quantity Takeoff
Extraction of highly detailed quantities not just by area or volume but by:
- Type (material specification)
- Construction phase
- Location (floor level, room, building section)
- Classification (CSI codes)

#### Advanced Quantity Takeoff Workflow
1. Clean and classify BIM model
- Make sure elements have correct IFC classes
2. Assign cost properties
- Add unit cost, material type, supplier info
3. Extract by grouped quantities
- Group takeoff reports (eg. by level or trade)
4. Export to spreadsheet
- Use IFC schedules or quantity export tools 

#### Quantity takeoff accuracy affects
- Procurement
- Contractor pricing
- Project feasibility analysis

## Value Engineering (VE)
A systematic method to improve the "value" of a project by reducing cost without sacrificing function or quality.

#### Focus on:
- Alternative materials
- Smarter construction methods
- Better design strategies

#### What are the key things to consider?
1. Understand the function of the material
- Ask: What is this material supposed to do?
	- Support weight?
	- Create enclosure?
	- Provide insulation or waterproofing?
2. Know the cost
- Check the:
	- Unit price (eg. per square meter, per bag, per sheet)
	- Labor to install (eg. easy, complex)
	- Availability (eg. easy to source locally?)
3. Look for substitutes
- Questions to ask:
	- What is the material supposed to do?
	- Can another material do the same job?
- Explore alternative using local sources
- Next, test your alternatives using these questions:
	- Does it serve the same purpose?
	- Will it last long?
	- Can any worker install it?
4. Evaluate trade-offs
- Review the following:
	- Pros and Cons
	- Durability and aesthetics
	- Ease of installation
	- Availability of the alternative material
	- Schedule of installation and labor

## Hands-on Discussion

1. Create another tab named "Session-14" in the sheet used previously in Session 13.

![s14_image](images/1.png)

2. Add the headers for the data we will add later

![s14_image](images/2.png)

3. Add the values for the first example in Column A to Column F

![s14_image](images/3.png)

4. Add a formula for the Cost Difference between the original material and alternative material
- For cost difference, positive numbers indicates added cost while negative numbers indicates savings

```
=F2-C2
```
![s14_image](images/4.png)
![s14_image](images/5.png)

5. Add the following values for Excavation in Column H to Column I

```
https://southstarhauling.com
```

- Why?
	- With an 8-hour workday, equipment rental costs are higher — but compare time saved versus manual excavation.
	- This is a real-world decision: spend more now to finish earlier, or save cost but risk delays.


![s14_image](images/6.png)

6. Add the values for the second example in Column A to Column F

![s14_image](images/7.png)

7. Copy the formula and paste in succeeding rows to apply it for all materials listed

![s14_image](images/8.png)

8. Add the following values for Foundation in Column H to Column I

```
https://business.shoppable.ph/holcim-b.523/holcim-excel-premium-portland-cement-40kg-or-advance-mineral-additives-p.26870
```

- Application of Ready-Mix Concrete
	- More practical for large projects where quality control and time efficiency are critical.
	- Delivered directly, already mixed to specifications → less chance of errors in water/cement ratio.
	- Saves labor time (no need for on-site batching).
	- Best for high-rise buildings, bridges, urban construction where deadlines are tight.
- Application of Site-Mixed Concrete
	- More practical for smaller projects or projects in areas with limited ready-mix access.
	- Cheaper overall, and you can adjust the mix on-site if changes are needed
	- Requires careful supervision to maintain consistency.
	- Useful in provincial or rural projects where delivery trucks can’t easily access the site.

![s14_image](images/9.png)

9. Add the values for the third example in Column A to Column F

![s14_image](images/10.png)

10. Copy the formula and paste in succeeding rows to apply it for all materials listed

![s14_image](images/11.png)

11. Add the following values for Wall Construction in Column H to Column I

```
https://www.dost.gov.ph/knowledge-resources/news/72-2021-news/2829-dost-eco-bricks
```

- Why?
	- CHB is widely available and familiar to workers, but needs thicker plastering → more labor + cement.
	- ICEB reduces plastering and speeds up assembly, leading to lower labor costs.

![s14_image](images/12.png)

12. Add the values for the fourth example in Column A to Column F

![s14_image](images/13.png)

13. Copy the formula and paste in succeeding rows to apply it for all materials listed

![s14_image](images/14.png)

14. Add the following values for Roofing in Column H to Column I

```
https://polylite.com.ph/product/stone-coated-roof-corona-shake/
https://shop.wilcon.com.ph/asa-roof-sheet-284300000063.html
```

- For this sample, we will show 2 types of alternatives
	- Stone-coated tiles are more expensive upfront, but you gain better insulation, aesthetics, and longevity—great for high-value homes or hot climates.
	- The budget ASA option shows how small cost differences can “unlock” better styles or features.

![s14_image](images/15.png)

#### Session Takeaways
- Value Engineering is not just cutting costs. It’s about balancing function, quality, and budget.
	- Sometimes the cheapest isn’t the best, and sometimes the alternative is smarter even if it’s not the strongest.
	- Remember the location: In the Philippine setting, do climate and natural disasters (typhoons, earthquakes) affect your choice of materials?
	- Would the decision be different if the project were in city vs. in the province?
	- Things to consider when doing value engineering:
		- Which material choice saves more money upfront, and which saves more in maintenance?
		Do cheaper alternatives sometimes cost more in the long run?
