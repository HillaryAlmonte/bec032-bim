# 6D to 8D BIM – Performance, Lifecycle, and Operations Essentials

#### Objectives
- Understand energy analysis basics (6D) so that students can assess sustainability performance early in the design.
- Learn 7D BIM that embeds asset management data for facilities so that buildings are ready for operational handover and long-term use.
- Learn basics of operational modeling and maintenance tracking (8D) so that students can support building lifecycle and facility upkeep through BIM.

## Energy Simulation Tools

#### Why Simulate Energy in BIM?
- Evaluate energy use, heating/cooling loads, daylighting, etc.
- Identify design improvements: window orientation, insulation, shading
- Reduce long-term operational costs and improve comfort

#### Common Tools (that work with or alongside IFC)
- OpenStudio
	- Whole-building energy simulation
	- Uses EnergyPlus engine, OpenBIM-friendly
- Ladybug Tools
	- Climate and daylight visualization	
	- Works inside Rhino/Grasshopper; IFC import possible
- BlenderBIM + Ifc2EnergyPlus
	- Convert IFC to EnergyPlus-ready input
	- CLI/script-based workflow

Ensure model has clean spatial data (IfcSpace), and envelope elements are classified (walls, windows, roofs) correctly before export to simulation.

## Green Building Concepts
These are measurable criteria that show how well a building performs in terms of energy efficiency, indoor comfort, and environmental impact.

![s15_image](images/1.png)

#### Green Building Certifications (PH & Global)

![s15_image](images/2.png)

#### How BIM Helps With These Standards:
- Store energy-related properties directly in the model
- Simulate performance (e.g., energy use, daylighting) for compliance
- Export BIM data for green assessment tools like BERDE or LEED Online
- Support documentation for credit submissions (e.g., material sourcing, light quality)

## Asset Tagging
- 7D BIM refers to embedding detailed asset information in the BIM model to support long-term facilities management, operations, and lifecycle planning.
- It's not just about what something looks like, it’s about:
	- what it is
	- who made it
	- how long it lasts
	- how much it will cost to operate and replace over its lifetime
- In a 7D-ready BIM model, each major asset (e.g., HVAC unit, lighting, switchgear) is tagged with metadata that supports facility maintenance and replacement.

## Lifecycle Costing
Lifecycle costing (LCC) tracks total ownership costs from acquisition to disposal. It's a core part of value engineering and sustainability planning.

#### Cost Components
- Initial cost: Purchase + installation
- Operation cost: Electricity, utilities
- Maintenance cost: Servicing, parts
- Replacement cost: Future re-purchase
- Disposal cost: Decommissioning or recycling

#### How 7D is Used in IFC Models
- BIM tools like BlenderBIM can attach this information using:
	- IfcTypeProduct - defines model-level properties (e.g., Daikin VRV type)
	- IfcAsset - tracks equipment with serials, history
	- IfcPropertySet - stores maintenance cycles, costs, and contacts
- When handed over to an FM (Facilities Management) system, the model acts as a living database of every major asset in the building.

#### Why It Matters
- Enables automated maintenance scheduling
- Improves accuracy of budgeting and cost planning
- Supports future renovations, audits, and compliance

## Facility Management Data Structures
- 8D BIM refers to model-enriched data for facility operations and long-term maintenance. 
- It extends 7D by not only embedding asset information, but also organizing it to support real-world facilities management systems (FMS/CMMS).

#### Core Elements of Facility Management (FM) Data Structures
- IfcTask
	- Describes actions (e.g., inspect, clean, replace)
- IfcEvent
	- Tracks incidents (e.g., leaks, system errors)
- IfcWorkPlan
	- Organizes sequences of facility-related activities
- IfcSpace, IfcZone
	- Supports room-level tracking of maintenance needs
- IfcDocumentReference
	- Attaches manuals, warranties, and service logs

#### What Kind of Data Is Stored?
- Preventive Maintenance:
	- Frequency (e.g., monthly, quarterly)
	- Task type (inspection, calibration, replacement)
- Service History:
	- Logs of who serviced what, when
	- Parts replaced or issues found
- Manuals and Documentation:
	- Linked files (PDF, images, QR codes)
	- Accessible through BIM viewer or mobile apps

#### Common Facility Tasks in 8D BIM
 
![s15_image](images/3.png)