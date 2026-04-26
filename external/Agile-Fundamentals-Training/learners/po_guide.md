# 🏙️ City Neighbourhood Prototyping in Lego/Minecraft – Product Vision & Product Owner's (P.O.) Guide

> **NOTE**  
> This guide is not a checklist and not a script.
> It is **for the P.O. only** and **should NOT be shared directly with participants**.

::::::::::::::::::::::::::::::::::::: callout 

## Important Note for P.O.

The course facilitators will clarify that:

- Lego/Minecraft is used as it is a good medium for making prototypes: It is easy to manipulate and update in short sprints.
- The developers are LEGO/MINECRAFT DEVELOPERS, and NOT software developers.
- The city prototype building is ONLY A GAME, there is no need to know about urban planning, or think about building regulations, or any other details that the Product Owner does not mention.
- The participants should suspend any knowledge they do have of City / Urban planning or similar and remember that building/adjusting the prototype is just a game, to teach Agile and Scrum methods.

As the P.O. you are free to:

* Bring new ideas
* Introduce new features
* Change priorities
* Decide what belongs in the MVP

You do **not** need to implement everything described here.

- Use this guide as inspiration and a starting point.
- If you want to be creative, experiment, or try a different approach: **do it**.
- If you are unsure what to do next, this guide provides examples you can follow.
- Do not provide all the information to participants at once. Allow them to ask questions and discover the product gradually, so they learn how to explore and understand a product through inquiry, just like in the real world.

:::::::::::::::::::::::::::::::::::::



## 1. Product Vision (A City Neighbourhood Prototype)

### Vision Statement

> UrbanBuild PLC wants your team to build a structured, Lego/Minecraft city neighbourhood, where they (as Stakeholders) can view prototypes, so that:
> 
> - A **City Planner** can visualise the neighbourhood zones;
> - A **Local Business Owner representative** can visualise the strategic placement of shops and other businesses; 
> - A **Citizen** (representative of all citizens) can visualise a conveniently designed residential neighbourhood and connected amenities.

### Problem Statement

Neighbourhoods often face:

- Uneven distribution of homes and civic buildings  
- Poor placement of schools, hospitals, parks, and banks  
- Inefficient road layouts

**The Prototype will allow the project team to:**  

- Visualise the neighbourhood design and connectivity (in a medium (Lego/Minecraft) that is easy to update in short sprints).
- Decide how they will eventually place residential, commercial, and civic zones when they build the real-life city. (Real-life building work takes place after this current project.)

**The P.O. will represent the Stakeholders**

- We will imagine, that the PO has a regular focus-group with the stakeholders and represents them all when attending any scrum meetings they are involved in.
- This focus group includes 1 city planner, 1 citizen who represents all citizens and 1 local business owner, representing all business owners.
- **Optionally**: these 3 stakeholders could attend the sprint review meetings (as they might in real-world sprint reviews), but the P.O. would need to role play them.


## 2. Personas

---

> **Note for PO:** Avoid explicitly stating which persona is primary or secondary. Allow participants to uncover this by asking questions. This helps them learn how to elicit requirements, think critically, and gain confidence in understanding stakeholder needs without relying on given answers.


### City Planner (Primary)
Responsible for:

- Ensuring the required zones are well positioned
- Designing roads
- Ensuring connectivity
- Linking the neighbourhood to the main city
- Planning civic amenities such as schools, parks, hospitals, and banks



> **Note for PO:** _In case people ask why the Planner is designated as the primary persona rather than the Citizen or local Business owner, here is the justification:_
> 
> - The Planner is the key role because they use the prototype and are responsible for ensuring compliance with the needs and regulations of residents and local business owners.
> - Since the main zones and skeleton (which the Planner requires) won’t exist, it would be unclear how citizen stakeholders could provide feedback, or how local business owner representatives could decide where to place their shops near roads, etc.



### Local Business Owner (Secondary)
Responsible for:

- Representing the businesses that will open shops or markets in the city
- Ensuring shops / businesses are well placed.

### Citizen (Secondary)
Responsible for:

- Representing the citizens who will eventually be living in residential zones in the neighbourhood
- Ensuring housing fairness
- Ensuring shared civic buildings, parks, hospitals, banks, and markets are accessible.

---

## 3. Core City Rules

### Zoning Rules
- Zones must be clearly defined using baseplates or boundary bricks
- No zone may be isolated
- All zones must connect to at least one other zone

### Road Rules
- Main roads must be **visibly wider** than internal roads
- Each zone must connect to a road
- The neighbourhood must connect to **at least one main city road**
- Dead-end zones are not allowed

### Housing Rules
- All houses within a zone must be **identical**
- Each residential zone must contain the **same number of houses**

### School Rules
- **One school serves exactly two residential zones**
- Schools must be placed **between** the two zones they serve
- No residential zone may exist without school access

### Commercial Rules
- Shops must be placed along **main roads**
- Shops must be grouped into commercial areas
- Shops may not be placed inside residential-only zones
- All shops must directly touch a road

### Civic Amenities Rules
- **Parks, Hospitals, and Banks** must be placed to ensure accessibility for all residential zones
- Each residential zone must have access to **at least one of each amenity**
- The **City Planner** is responsible for placement; **the Citizen** uses and interacts with amenities
- Amenities must be visually distinguishable (for example Lego/Minecraft baseplates, markers, or special builds)
- All amenities of the same type must follow a uniform design and occupy an equal footprint, ensuring fairness, visual consistency, and easy recognition across the neighbourhood. For example: all parks use the same baseplate size and layout, all hospitals follow the same building model, and all banks use an identical structure. No amenity of the same type may be larger, more detailed, or visually dominant than another


---

## 4. User Story Map 


## 4.1 – City Planner

### Activity: Design Neighbourhood Structure

*Goal: Plan the overall layout of the neighbourhood.*

#### Epic 1: Plan Zones

| ID    | Title                          | User Story                                                                                    | Acceptance Criteria                                               |
| ----- | ------------------------------ | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1.1.1 | Create Clearly Defined Zones   | As a City Planner, I want to divide the neighbourhood into clear zones so that the layout is organized. | Zones are visually separated using baseplates or boundary bricks. |
| 1.1.2 | Ensure All Zones Are Connected | As a City Planner, I want all zones to be connected by roads so no area is isolated.                   | Every zone has at least one road connection.                      |

#### Epic 2: Connect Neighbourhood to City

| ID    | Title                     | User Story                                                       | Acceptance Criteria                               |
| ----- | ------------------------- | ---------------------------------------------------------------- | ------------------------------------------------- |
| 1.1.3 | Connect to Main City Road | As a City Planner, I want the neighbourhood connected to a main city road. | At least one wide road connects to the city road. |

---

### Activity: Define Road Standards

*Goal: Establish road hierarchy and connectivity.*

#### Epic 1: Main and Internal Roads

| ID    | Title                 | User Story                                                                | Acceptance Criteria                                 |
| ----- | --------------------- | ------------------------------------------------------------------------- | --------------------------------------------------- |
| 1.2.1 | Build Wide Main Roads | As a City Planner, I want main roads to be wide so they act as primary connectors. | Main roads are visibly wider than internal roads.   |
| 1.2.2 | Build Internal Roads  | As a City Planner, I want each zone to have internal roads for access.             | Roads exist within zones and connect to main roads. |

#### Epic 2: Road Efficiency

| ID    | Title                | User Story                                 | Acceptance Criteria                         |
| ----- | -------------------- | ------------------------------------------ | ------------------------------------------- |
| 1.2.3 | Avoid Dead-End Zones | As a City Planner, I want zones to avoid dead ends. | Zones have through-roads or multiple exits. |

---

### Activity: Place Civic Amenities

*Goal: Ensure residents have access to essential services.*

#### Epic 1: Schools and Parks

| ID    | Title                       | User Story                                                                             | Acceptance Criteria                                 |
| ----- | --------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1.3.1 | Place Schools Between Zones | As a City Planner, I want schools placed between two zones so they serve residents efficiently. | Each school serves exactly two residential zones.   |
| 1.3.2 | Place Parks                 | As a City Planner, I want parks accessible to all residential zones.                            | Each residential zone has at least one park nearby. |

#### Epic 2: Hospitals and Banks

| ID    | Title           | User Story                                           | Acceptance Criteria                                         |
| ----- | --------------- | ---------------------------------------------------- | ----------------------------------------------------------- |
| 1.3.3 | Place Hospitals | As a City Planner, I want hospitals reachable from all zones. | Every residential zone has access to at least one hospital. |
| 1.3.4 | Place Banks     | As a City Planner, I want banks available to all residents.   | Every residential zone has access to at least one bank.     |

---

## 4.2 – Local Business Owner

### Activity: Place Commercial Buildings

*Goal: Strategically place businesses for visibility and accessibility.*

#### Epic 1: Initial Placement

| ID    | Title                     | User Story                                                          | Acceptance Criteria                             |
| ----- | ------------------------- | ------------------------------------------------------------------- | ----------------------------------------------- |
| 2.1.1 | Place Shops on Main Roads | As a Local Business Owner, I want shops along main roads so they are easy to find.  | Shops are adjacent to wide roads.               |
| 2.1.2 | Cluster Shops Together    | As a Local Business Owner, I want shops grouped together to form a commercial area. | Shops are placed next to each other.            |
| 2.1.3 | Separate Shops from Homes | As a Local Business Owner, I want shops kept out of residential zones.              | Shops are not placed in residential-only zones. |

#### Epic 2: Expansion & Standards

| ID    | Title                          | User Story                                          | Acceptance Criteria                        |
| ----- | ------------------------------ | --------------------------------------------------- | ------------------------------------------ |
| 2.2.1 | Add Shops Consistently         | As a Local Business Owner, I want new shops to match existing ones. | All shops follow the same design.          |
| 2.2.2 | Keep Shops Road-Accessible     | As a Local Business Owner, I want every shop to touch a road.       | Each shop is directly connected to a road. |
| 2.2.3 | Maintain Commercial Boundaries | As a Local Business Owner, I want clear commercial boundaries.      | Commercial zones are visually marked.      |

---

## 4.3 – Citizen

### Activity: Live in Organized Residential Areas

*Goal: Ensure fair, structured housing.*

#### Epic 1: Housing Structure

| ID    | Title                    | User Story                                           | Acceptance Criteria                      |
| ----- | ------------------------ | ---------------------------------------------------- | ---------------------------------------- |
| 3.1.1 | Live in Identical Houses | As a Citizen, I want houses in my zone to be identical.  | All houses use the same Lego/Minecraft model.      |
| 3.1.2 | Equal Housing Per Zone   | As a Citizen, I want equal housing density across zones. | Each zone has the same number of houses. |

#### Epic 2: Civic Access

| ID    | Title                      | User Story                                               | Acceptance Criteria                                         |
| ----- | -------------------------- | -------------------------------------------------------- | ----------------------------------------------------------- |
| 3.1.3 | Share Schools Across Zones | As a Citizen, I want schools shared between zones.           | One school serves exactly two zones.                        |
| 3.2.1 | Access Schools             | As a Citizen, I want schools placed between zones.           | Schools sit at zone boundaries.                             |
| 3.2.2 | Limit School Coverage      | As a Citizen, I want no school to serve more than two zones. | Each school connects to only two zones.                     |
| 3.2.4 | Access Parks               | As a Citizen, I want parks nearby.                           | Every residential zone has access to at least one park.     |
| 3.2.5 | Access Hospitals           | As a Citizen, I want hospitals accessible.                   | Every residential zone has access to at least one hospital. |
| 3.2.6 | Access Banks               | As a Citizen, I want banks accessible.                       | Every residential zone has access to at least one bank.     |

---

## 5. Release Plan

### MVP – Core Neighbourhood Layout

**Release Goal** (SMART)
Build a fully connected neighbourhood with clearly defined zones, main and internal roads, residential housing, schools, parks, and initial shops along main roads so participants can start exploring basic urban planning and business placement in the first sprint.

* **City Planner:** 1.1.1, 1.1.2, 1.1.3, 1.2.1, 1.2.2, 1.3.1, 1.3.2, 1.3.3, 1.3.4
* **Local Business Owner:** 2.1.1
* **Citizen:** 3.1.1, 3.1.2, 3.2.1, 3.2.4, 3.2.5, 3.2.6

### Release 2 – Standards & Consistency

**Release Goal** (SMART)
Standardize road layouts and zoning rules, optimize school coverage, and organize commercial areas into clusters so every residential zone has fair access to essential civic amenities and shops are visually grouped and separated from homes by the end of the second sprint.

* **City Planner:** 1.2.3
* **Local Business Owner:** 2.1.2, 2.1.3
* **Citizen:** 3.1.3, 3.2.2


### Release 3 – Balanced Expansion

**Release Goal** (SMART)
Finalize the commercial areas by enforcing consistent shop design, road accessibility, and clear commercial boundaries, while maintaining connectivity, housing consistency, and civic accessibility in the final sprint.

* **City Planner:** Any further zone adjustments following same planning rules
* **Local Business Owner:** 2.2.1, 2.2.2, 2.2.3
* **Citizen:** (no additional stories; focus is on maintenance of previous civic access)
