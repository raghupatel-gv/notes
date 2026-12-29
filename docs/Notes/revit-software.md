# Autodesk Revit Software

## What Is Revit?

Autodesk Revit is a Building Information Modeling (BIM) software used to design, document, analyze, and coordinate buildings. It uses one coordinated, intelligent model containing both 3D geometry and information such as type, material, dimensions, fire rating, and performance data.

Revit is discipline-based and can be used for:

- Architectural modeling
- Structural modeling
- MEP design and coordination
- Construction documentation
- Visualization and analysis
- Quantity extraction and scheduling

## Key Features

| Feature | Purpose |
| --- | --- |
| Parametric elements | Automatically update related views and dimensions when a model changes |
| Families | Reusable component definitions such as doors, windows, beams, columns, and equipment |
| Views | Plans, elevations, sections, 3D views, details, schedules, and legends |
| Sheets | Organized drawing sets prepared for issue and print |
| Schedules | Data tables generated from model parameters |
| Worksharing | Allows multiple users to collaborate in a central model |
| Families and templates | Standardize project setup, elements, annotations, and documentation |
| Links | Coordinate external Revit, CAD, IFC, and point-cloud models |

## Model Elements

Revit elements are divided into several categories:

- **System families:** Walls, floors, roofs, ceilings, stairs, and rails
- **Loadable families:** Doors, windows, furniture, columns, beams, and equipment
- **In-place families:** Custom project-specific geometry
- **Annotation elements:** Dimensions, tags, text, symbols, and detail items

Elements have instance parameters and type parameters:

- **Instance parameters** vary between individual elements.
- **Type parameters** apply to every instance of a selected element type.

## Project Workflow

1. Create a project using the required architectural, structural, or MEP template.
2. Set project units, naming standards, and levels.
3. Create grids and establish the required project coordinate system.
4. Define worksets and enable worksharing when collaboration is required.
5. Link reference drawings and models.
6. Build the model using appropriate families and element categories.
7. Apply parameters, views, filters, sheets, tags, and schedules.
8. Coordinate with other disciplines and resolve clashes.
9. Issue drawings and reports from the controlled model.

## Families

A family is a set of components that share common properties, a graphic representation, and a parameter set.

| Family Type | Examples |
| --- | --- |
| System family | Wall, floor, roof, ceiling, pipe, duct |
| Loadable family | Door, window, beam, column, light fixture |
| In-place family | A custom element created directly in a project |

A well-designed family should be:

- Simple and efficient
- Properly classified
- Defined with useful parameters
- Correctly constrained
- Tested in the required views
- Free of unnecessary imported CAD data

## Views and Sheets

Views are model windows used to create or review design information. Common views include:

- Floor plans
- Reflected ceiling plans
- Elevations
- Sections
- Details
- 3D views
- Schedules

Sheets organize views into drawing documents. A sheet normally contains:

- A title block
- Drawing views
- Revisions
- Sheet information
- Project information

Changes made in a view update the coordinated model, while also displaying in every related view according to visibility and graphic settings.

## Worksharing

Worksharing allows team members to work in the same project. In a workshared project:

- The central model stores the shared project state.
- Users create local copies for normal working.
- Worksets divide elements into manageable parts.
- Synchronize with Central publishes local changes and receives updates.
- Relinquishing elements ends ownership of borrowed elements.

## Collaboration and Coordination

Revit supports coordination through:

- Linked models
- Shared coordinates
- Worksets
- BIM 360 or Autodesk Construction Cloud
- Clash detection with Navisworks or Coordination tools
- Issue and model review workflows

The BIM Execution Plan should define naming, file structure, model division, coordinate conventions, delivery standards, and synchronization requirements.

## Typical Revit Commands and Areas

| Area | Common Use |
| --- | --- |
| Architecture tab | Walls, doors, windows, roofs, stairs, and components |
| Structure tab | Grids, columns, beams, foundations, and framing |
| Systems tab | Pipes, ducts, cable trays, and MEP systems |
| Insert tab | Link or import CAD, Revit, and other model formats |
| Annotate tab | Dimensions, tags, text, and revision clouds |
| View tab | Templates, visibility controls, schedules, and graphics |
| Manage tab | Project settings, materials, parameters, links, and coordinates |
| Modify tab | Align, copy, move, rotate, trim, and edit elements |

## Common Revit Challenges

- Over-modeling with too much detail
- Poor family optimization
- Incorrect coordinates
- Duplicate or conflicting elements
- Large file size
- Excessive or unnecessary worksets
- Importing unsupported CAD information
- Missing parameters or inconsistent naming
- Infrequent synchronization

## Interview Questions and Answers

### What is the main purpose of Revit?

Revit is used to create a coordinated 3D BIM model and generate drawings, schedules, quantities, and project information from that model.

### What is a Revit family?

A Revit family is a reusable set of elements with shared geometry and parameters. It can contain loadable components, system elements, or project-specific in-place elements.

### What is the difference between an instance parameter and a type parameter?

An instance parameter controls properties of individual elements. A type parameter controls a property shared by all instances of the selected type.

### What is worksharing?

Worksharing is Revit's method for allowing multiple users to collaborate on one project. Each user works in a local file and synchronizes changes with the central model.

### What is the difference between a local file and a central file?

The central file is the shared master model stored in a supported network or cloud location. A local file is the user's working copy used for daily editing.

### Why is coordination important in Revit?

Coordination ensures that architectural, structural, and MEP models align correctly and that clashes or design conflicts are identified before construction.
