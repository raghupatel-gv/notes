# Technical Interview Questions

## What is BIM?

BIM (Building Information Modeling) is a digital representation of physical and functional characteristics of a building used for design, construction and facility management.

## Difference Between BIM and CAD

| CAD | BIM |
| --- | --- |
| 2D drawings | 3D intelligent model |
| No attached data | Data-rich model |
| Limited coordination | Multidisciplinary coordination |


## What is LOD in BIM?

- LOD = Level of Development

**Examples:**

| LOD | Meaning |
| --- | --- |
| LOD 100 | Concept DESIGN |
| LOD 200 | Schematic Design (BIM 2D) |
| LOD 300 | Detailed Design (BIM 3D) |
| LOD 350 | Construction and documentation |
| LOD 400 | Fabrication & Assembly (BIM 4D and 5D) |
| LOD 500 | As-Built (BIM 6D and 7D) |

### LOD 100 - Concept Design

The building 3D model is developed to represent the information on basic level. Thereby, only conceptual model creation is possible in this stage. Parameters like area, height, volume, location and orientation are defined.

### LOD 200 - Schematic Design (BIM 2D)

General model where elements are modelled with approximate quantities, size, shape, location and orientation. We can also attach non- geometric information to the model elements.

### LOD 300 - Detailed Design (BIM 3D)

Accurate modelling and shop drawings where elements are defined with specific assemblies, precise quantity, size, shape, location and orientation. Here too we can attach non- geometric information to the model elements.

### LOD 350 - Construction Documentation

It includes model detail and element that represent how building elements interface with various systems and other building elements with graphics and written definitions.

### LOD 400 - Fabrication & Assembly (BIM 4D and 5D)

Model elements are modelled as specific assemblies, with complete fabrication, assembly, and detailing information in addition to precise quantity, size, shape, location and orientation. Non- geometric information to the model elements can also be attached.

### LOD 500 - As-Built (BIM 6D and 7D)

Elements are modelled as constructed assemblies for Maintenance and operations. In addition to actual and accurate in size, shape, location, quantity, and orientation, non-geometric information is attached to modelled elements. - Laser scanning of site and rendering to BIM is also one of the services included in this package.

## Coordinate Points in Revit

### Internal Origin (IO)

**Definition:**
The Internal Origin is the fixed, invisible base coordinate system of the Revit model.

**Key Points:**

- It is created automatically when you start a project
- It cannot be moved or deleted
- All geometry in Revit is ultimately calculated from this point
- It ensures model stability and accuracy

**Interview Line (Best Answer):**
“Internal Origin is the fixed reference point in Revit that defines the true coordinate system of the model and cannot be modified.”

### Project Base Point (PBP)

**Definition:**
The Project Base Point defines the local coordinate system used for modeling and documentation.

**Key Points:**

- Used for setting project coordinates (0,0,0) for working drawings
- Can be moved (clipped/unclipped)
- Helps in relative positioning inside the project
- Usually placed at a logical point like:
- Building corner
- Grid intersection

Clipped vs Unclipped:

- Clipped ON: Moves the entire model
- Clipped OFF: Moves only the base point (not the model)

**Interview Line:**
“Project Base Point is used to define the local project coordinate system for modeling and documentation purposes.”

### Survey Point (SP)

**Definition:**
The Survey Point represents the real-world geographic location of the project.

**Key Points:**

- Used for shared coordinates with other disciplines (civil, GIS)
- Defines true north, elevation, and site position
- Important for large projects and multi-model coordination
- Helps link models accurately from different teams

**Example:**

- Real-world coordinates from survey:
- Northing: 1,234,567
- Easting: 345,678
- Elevation: 900 m

**Interview Line:**
“Survey Point defines the real-world coordinates of the project and is used for coordination with external models and site data.”

| Point | Purpose | Can Move? | Usage |
| --- | --- | --- | --- |
| Internal Origin | System origin | ❌ No | Backend reference |
| Project Base Point | Local project coordinates | ✅ Yes | Modeling & drawings |
| Survey Point | Real-world coordinates | ✅ Yes | Site & coordination |

### One-Line Interview Answer

“In Revit, the Internal Origin is the fixed system reference, the Project Base Point defines the local project coordinate system, and the Survey Point represents the real-world location used for coordination.”

### Pro Interview Tips

- If interviewer goes deeper, say:

“We should avoid moving Internal Origin.”
“Use Project Base Point for modeling accuracy.”
“Use Survey Point when working with shared coordinates or linking models.”

## Central Files and Worksharing

### Central File in Revit

**Definition:**
A Central File is the main master Revit model stored in a shared location, which allows multiple users to work on the same project simultaneously using worksharing.

### 🔑 Key Concept

- Central File = Main file (Master Model)
- Team members don’t work directly on it
- They create Local Files from it

### 🔁 How It Works

1. Central file is saved in:
- Server / BIM 360 / shared folder
2. Each user:
- Creates a Local File
- Works on their own copy
3. Changes are:
- Synced back to Central File using:
- Synchronize with Central

### 🔧 Important Features

- ✅ Worksharing

- Allows multiple users to work together
- Controlled using Worksets

- ✅ Worksets

- Divide model into parts:
- Architecture
- Structure
- MEP

- ✅ Element Ownership

- When you edit something → you “borrow” it
- Prevents conflicts between users

### Central and Local File Types

| File Type | Purpose |
| --- | --- |
| Central File | Main shared model |
| Local File | User’s working copy |

### 🚀 Advanced Points (Impress Interviewer)

You can add:

“We should never work directly on the Central File.”
“Always create a Local File before starting work.”
“Regular synchronization is important to avoid conflicts.”
“Central File is essential for BIM collaboration in large projects.”

### ⚠️ Common Mistakes (Good to Mention)

- Editing Central File directly ❌
- Not syncing regularly ❌
- Not relinquishing elements ❌

### Worksets (Full Explanation)

**Definition:**
Worksets are used in Revit to divide a project into smaller parts so multiple team members can work simultaneously.

### 🔑 Types of Worksets

1. User Worksets

- Created by team members
**Example:**
- Architecture
- Structure
- Interiors

2. System Worksets (Default)

- Shared Levels and Grids
- Project Standards
- Not editable like user worksets

### 🔧 Key Concepts

- ✅ Element Ownership

- When you edit an element → you own/borrow it
- Others cannot edit until you release it

- ✅ Borrowing vs Ownership

- Borrowing: Temporary edit
- Ownership: Full control of workset

- ✅ Visibility Control

- Turn worksets ON/OFF to improve performance

### What is a Central File?

**Answer:**
“A Central File in Revit is the main master model stored in a shared location that allows multiple users to collaborate through worksharing.”

### What is a Local File?

**Answer:**
“A Local File is a copy of the Central File created by each user to work on the project individually, which is later synchronized with the Central File.”

### What is Worksharing?

**Answer:**
“Worksharing is a feature in Revit that allows multiple users to work on the same project simultaneously by using a central file and local files.”

### What are Worksets?

**Answer:**
“Worksets are divisions within a Revit project that split the model into smaller sections, allowing team members to work efficiently by controlling element ownership and visibility.”

### Difference Between Central File and Local File

**Answer (Best Table Format):**

| Central File | Local File |
| --- | --- |
| Main master model | User’s working copy |
| Stored in shared location | Stored on user’s system |
| Used for coordination | Used for daily work |
| Not edited directly | Edited by users |
| Receives all updates | Sends updates to central |

### What is Synchronize with Central?

**Answer:**
“Synchronize with Central is the process of saving your changes from the Local File to the Central File and updating your model with changes made by other users.”

Extra Point:

- It = Save + Update (both directions)

### What is Reload Latest?

**Answer:**
“Reload Latest updates your Local File with the latest changes from the Central File without saving your own changes.”

Difference Tip:

- Reload Latest → Only receive updates
- Sync with Central → Send + Receive updates

### What is Element Borrowing?

**Answer:**
“Element borrowing is when a user temporarily takes permission to edit an element owned by another workset or user.”

**Example:**

- You edit a wall → Revit automatically borrows it for you

### What happens if two users edit the same element?

**Answer:**
“If two users try to edit the same element, Revit gives editing rights to the first user, and the second user will be blocked and prompted to request permission or wait until the element is released.”

Pro Line:

“Revit prevents conflicts using element ownership.”

### What is Relinquish?

**Answer:**
“Relinquish means releasing the ownership of elements or worksets so that other team members can edit them.”

**When to use:**

- Before closing project
- After synchronization

### What is BIM?

“BIM (Building Information Modeling) is a process of creating and managing digital representations of physical and functional characteristics of a building.”

### What is LOD?

“LOD means Level of Development. It defines the level of detail and information in a BIM model, such as LOD 100 to LOD 500.”

### What is BEP?

“BEP (BIM Execution Plan) is a document that defines BIM standards, workflows, responsibilities, naming conventions, and coordination procedures for a project.”

### What is clash detection?

“Clash detection is the process of identifying conflicts between different disciplines like structure, architecture, and MEP using tools like Navisworks.”

### Difference between Central file and Local file?

“Central file is the main project file stored on the server, while local file is a copy used by individual users to work simultaneously.”

### What is workset?

“Workset is a feature in Revit that allows multiple users to work on different parts of the model simultaneously.”

### What is family in Revit?

“Family is a group of elements with similar properties, like doors, windows, or furniture, which can be reused in the project.”

### What is shared coordinates?

“Shared coordinates help align multiple models (architecture, structure, and MEP) in the same real-world position.”

## Parameters in Autodesk Revit

### What is a Parameter?

A parameter is a piece of information or property that controls an element in Revit.

**Examples:**

- Width = 300 mm
- Height = 600 mm
- Material = Concrete
- Mark = C1

Without parameters, Revit objects are just geometry.

### FAMILY PARAMETER

**Definition**

“Family parameters are parameters created inside a family and used only within that family.”

**Key Points:**

- Created in Family Editor
- Controls geometry (width, height, etc.)
- Cannot be used in schedules (unless shared)

**Example:**

- Door width inside family
- Table height

### SHARED PARAMETER (VERY IMPORTANT 🔥)

**Definition**

“Shared parameters are parameters stored in an external file and can be used across multiple families and projects.”

**Key Points:**

- Stored in .txt file
**Used for:**
- Tags
- Schedules
- Export (IFC)

**Example:**

- Door Fire Rating
- Asset ID

### PROJECT PARAMETER

**Definition**

“Project parameters are parameters added to a project and applied to specific categories like walls, doors, etc.”

**Key Points:**

- Created inside project
- Used in schedules
- Not shared outside project

**Example:**

- Wall finish
- Door comments

### GLOBAL PARAMETER (ADVANCED 🔥)

**Definition**

“Global parameters are used to control multiple elements in a project with a single value.”

**Key Points:**

- Works like a master control
- Can drive dimensions

**Example:**

- Floor-to-floor height
- Standard door height across project

### SYSTEM PARAMETER

**Definition**

“System parameters are built-in parameters in Revit that cannot be modified or deleted.”

**Key Points:**

- Default parameters
- Always available

**Example:**

- Level
- Area
- Volume

### 🎯 BEST INTERVIEW SUMMARY (USE THIS 🔥)

“Family parameters are used within a family, shared parameters are used across projects and for tagging, project parameters are used within a project for categories, global parameters control multiple elements, and system parameters are built-in default parameters.”

### ❗ COMMON CONFUSION (VERY IMPORTANT)

| Parameter Type | Can Schedule | Can Tag | Reusable |
| --- | --- | --- | --- |
| Family | ❌ | ❌ | ❌ |
| Shared | ✅ | ✅ | ✅ |
| Project | ✅ | ❌ | ❌ |
| Global | ❌ | ❌ | ❌ |
| System | ✅ | ✅ | Default |

### Family Parameter: Type vs Instance

### Type Parameter

Changes all elements of the same type.

**Example:**
You have 10 columns of type 300×600.

If you change Width from 300 → 350 mm, all 10 columns update.

### Instance Parameter

Changes only the selected element.

**Example:**
You have 10 columns.

Change the Height of one column from 3 m → 4 m.

Only that one column changes.

**Interview Question:**

When do you use a Shared Parameter instead of a Family Parameter?

**Answer:**

I use a Family Parameter to control the geometry or behavior of a single family. I use a Shared Parameter when the information must appear in Schedules, Tags, or be reused across multiple families and projects, such as Fire Rating, Asset ID, or Manufacturer.

Fire Rating means how long a building element can resist fire while maintaining its required performance. It is usually measured in minutes or hours.

**Examples:**

- 30 minutes
- 60 minutes (1 hour)
- 90 minutes
- 120 minutes (2 hours)

### Example in Revit

Suppose you have a fire-rated door.

- Its properties may include:

- Door Type: Single Flush
- Width: 900 mm
- Height: 2100 mm
- Fire Rating: 120 min

### Interview Question

Q: Why is Fire Rating usually created as a Shared Parameter?

**Answer: Because it needs to appear in both Schedules and Tags, and it may be required across multiple families and projects. A Family Parameter alone cannot do this.**

## Structural Families

### ✅ Structural Families (Loadable + System)

- 🔹 1. Structural Columns

- RCC Column
- Steel Column

**Category:** Structural Column

**Parameters:**

- Size (300x600, etc.)
- Material

- 🔹 2. Structural Framing (Beams)

- RCC Beam
- Steel Beam (I-section)

**Category:** Structural Framing

**Parameters:**

- Depth
- Width

- 🔹 3. Foundations

- Isolated Footing
- Pile Foundation

**Category:** Structural Foundation

- 🔹 4. Structural Connections (Advanced 🔥)

- Base plate
- Beam-column connection

- 🔹 5. Rebar (Detailing Level)

- Reinforcement bars

**Interview Line (Structural)**

“In structural modeling, families include columns, beams, foundations, and reinforcement elements, which are used to represent load-bearing components.”

## Architectural Families

### ✅ Architectural Families

- 🔹 1. Doors (Loadable Family)

- Single door
- Double door

Parameters:

- Width
- Height
- Material

- 🔹 2. Windows

- Sliding window
- Fixed window

- 🔹 3. Furniture

- Chair
- Table
- Bed

- 🔹 4. Casework

- Kitchen cabinets
- Wardrobes

- 🔹 5. Curtain Wall Panels

- Glass panels
- Mullions

- 🔹 6. Walls, Floors (System Families)

- Basic wall
- Floor slab

**Interview Line (Architectural)**

“In architectural modeling, families include doors, windows, furniture, curtain walls, and finishes, which define the building layout and aesthetics.”

### 🔥 KEY DIFFERENCE (VERY IMPORTANT)

| Architectural | Structural |
| --- | --- |
| Focus on space & design | Focus on load & strength |
| Doors, windows, furniture | Columns, beams, footing |
| Finishes & aesthetics | Structural stability |

### 🎤 PERFECT COMBINED ANSWER (USE THIS 🔥)

“In architectural modeling, families include doors, windows, furniture, curtain walls, and walls, which define layout and aesthetics. In structural modeling, families include columns, beams, slabs, and foundations, which represent load-bearing elements of the building.”

## Drafting Views in Revit

**Perfect Interview Answer**

“A Drafting View in Autodesk Revit is a 2D view used to create detail drawings that are not directly linked to the 3D model. It is mainly used for annotations, standard details, and construction details.”

### 🧱 KEY FEATURES (VERY IMPORTANT 🔥)

- ✔ 100% 2D view
- ✔ Not connected to model geometry
- ✔ Used for detailing & documentation
- ✔ Can be reused across multiple sheets

### 🧪 WHERE WE USE DRAFTING VIEW?

- 🔹 1. Construction Details

- Wall section detail
- Floor junction detail

- 🔹 2. Standard Details

- Door fixing detail
- Window sill detail

- 🔹 3. Typical Notes & Legends

- General notes
- Symbols

### ⚙️ HOW TO CREATE (PRACTICAL STEP)

1. Go to: View Tab
2. Click: Drafting View
3. Set scale (1:10, 1:20, etc.)
4. Add:
- Detail lines
- Text
- Components

### 🎯 DIFFERENCE (IMPORTANT INTERVIEW POINT 🔥)

### Drafting View vs Model View

| Drafting View | Model View |
| --- | --- |
| 2D only | 2D + 3D |
| Not linked to model | Linked to model |
| Used for detailing | Used for design |
