# F1 Front Wing CFD Analysis

## 1. Project Overview

This project presents a computational fluid dynamics (CFD) analysis of a Formula 1 front wing. The main objective of the project was to study the external airflow behavior around the front wing and evaluate its aerodynamic performance using ANSYS Fluent.

The analysis focused on airflow distribution, velocity vectors, pressure contours, mesh generation, boundary condition setup, turbulence modeling, and CFD post-processing results.

## 2. Engineering Problem

The front wing is one of the most important aerodynamic components of a Formula 1 car. It controls airflow around the vehicle, contributes to downforce generation, and affects the overall aerodynamic balance of the car.

The engineering problem in this project was to analyze how air flows around an F1 front wing and how pressure and velocity distributions develop around the wing geometry.

The project aimed to answer the following engineering questions:

* How does the airflow behave around the front wing?
* How are pressure regions distributed across the wing surface?
* How does the wing geometry influence velocity distribution?
* How can CFD results be used to evaluate aerodynamic performance?
* How can mesh quality and boundary conditions affect simulation reliability?

## 3. My Role in the Project

In this project, I worked on the CFD modeling, simulation setup, and result evaluation process. My responsibilities included:

* Studying the aerodynamic role of the F1 front wing
* Preparing the front wing geometry for CFD analysis
* Creating the external flow domain
* Defining inlet, outlet, and wall boundary conditions
* Generating and evaluating the computational mesh
* Checking mesh quality using skewness and orthogonal quality values
* Setting up the CFD simulation in ANSYS Fluent
* Selecting air as the working fluid
* Applying a steady-state turbulent flow model
* Using the standard k-epsilon turbulence model
* Setting the inlet velocity to 100 m/s
* Running the simulation process
* Post-processing velocity and pressure results
* Interpreting the aerodynamic behavior of the front wing

## 4. Tools & Software Used

* ANSYS Fluent
* ANSYS DesignModeler
* ANSYS Meshing
* CFD-Post
* CFD simulation methods
* Aerodynamic analysis principles
* Mesh quality evaluation

## 5. Step-by-Step Project Workflow

### Step 1: Understanding the Aerodynamic Function of the Front Wing

The project started by studying the aerodynamic role of the Formula 1 front wing. The front wing is responsible for controlling airflow, generating downforce, reducing lift, and guiding air toward the rest of the car body.

![Front Wing Overview](images/front-wing-overview.png)

### Step 2: Studying the Front Wing Components

The main components of the front wing were reviewed, including the main plane, flaps, cascade elements, turning vanes, and endplates. These components affect airflow direction, vortex generation, pressure distribution, and downforce behavior.

![Front Wing Components](images/front-wing-components.png)

### Step 3: Preparing the CAD Geometry

The front wing geometry was prepared inside the ANSYS environment. The CAD model was imported and positioned inside the external flow domain for CFD analysis.

![CAD Model](images/cad-model.png)

### Step 4: Creating the Computational Mesh

A computational mesh was generated around the front wing geometry. The mesh was created to capture the airflow behavior around the wing surface and inside the external flow domain.

The generated mesh included:

* **Number of nodes:** 187,943
* **Number of elements:** 1,009,463

![Mesh Model](images/mesh-model.png)

### Step 5: Mesh Quality Evaluation

Mesh quality was evaluated using skewness and orthogonal quality metrics. These metrics are important because poor mesh quality can negatively affect CFD accuracy and numerical stability.

The mesh quality values included:

* **Maximum skewness:** 0.93316
* **Minimum orthogonal quality:** 0.16

![Mesh Quality](images/mesh-quality.png)

### Step 6: Defining Boundary Conditions

The external flow domain was prepared by defining the main boundary conditions:

* **Inlet:** Airflow entry region
* **Outlet:** Airflow exit region
* **Wall:** Solid surfaces and domain walls

These boundary conditions were required to represent the external aerodynamic flow around the front wing.

![Boundary Conditions](images/boundary-conditions.png)

in 

![Boundary Conditions](images/boundary-conditions1.png)

out 

![Boundary Conditions](images/boundary-conditions2.png)

wall


### Step 7: Setting up the CFD Model in ANSYS Fluent

The CFD simulation was set as a steady-state turbulent flow problem. Air was selected as the working fluid, and the standard k-epsilon turbulence model with standard wall functions was used.

Main setup settings:

* **Flow type:** Steady-state
* **Working fluid:** Air
* **Turbulence model:** Standard k-epsilon
* **Wall treatment:** Standard wall functions
* **Inlet velocity:** 100 m/s
* **Number of iterations:** 50

![Fluent Setup](images/fluent-setup.png)

### Step 8: Running the Simulation

After defining the geometry, mesh, material properties, boundary conditions, and turbulence model, the CFD simulation was calculated in ANSYS Fluent.

The objective was to obtain pressure and velocity results that describe the airflow behavior around the front wing.

### Step 9: Post-Processing Velocity Results

Velocity results were analyzed using velocity vectors. The velocity vectors helped visualize how air moves around the wing, how it accelerates near curved surfaces, and how the wing geometry affects airflow direction.

![Velocity Results](images/velocity-results.png)

### Step 10: Post-Processing Pressure Results

Pressure contours were analyzed to evaluate high-pressure and low-pressure regions around the wing. These pressure differences are important for understanding the aerodynamic performance and downforce behavior of the front wing.

![Pressure Results](images/pressure-results.png)

## 6. Engineering Analysis Performed

The project included the following engineering analysis steps:

* External aerodynamic flow analysis
* CFD model preparation
* Computational mesh generation
* Mesh quality evaluation
* Boundary condition definition
* Turbulence model selection
* Airflow velocity analysis
* Pressure contour analysis
* CFD post-processing
* Aerodynamic performance interpretation

## 7. Key Simulation Settings and Results

* **Software:** ANSYS Fluent
* **Analysis type:** External aerodynamic flow analysis
* **Flow condition:** Steady-state turbulent flow
* **Working fluid:** Air
* **Turbulence model:** Standard k-epsilon
* **Inlet velocity:** 100 m/s
* **Mesh nodes:** 187,943
* **Mesh elements:** 1,009,463
* **Maximum skewness:** 0.93316
* **Minimum orthogonal quality:** 0.16
* **Post-processing results:** Velocity vectors and pressure contours

## 8. Project Images and Explanation

### Front Wing Aerodynamic Concept

This image shows the general aerodynamic function of an F1 front wing and how airflow interacts with the wing surface.

![Front Wing Overview](images/front-wing-overview.png)

### Front Wing Components

This image shows the main parts of the front wing, including the main flap, cascade, turning vanes, and endplate.

![Front Wing Components](images/front-wing-components.png)

### CAD Model

This image shows the front wing geometry prepared inside the ANSYS environment before meshing and simulation.

![CAD Model](images/cad-model.png)

### Mesh Model

This image shows the generated computational mesh around the front wing.

![Mesh Model](images/mesh-model.png)

### Mesh Quality

This image shows mesh quality evaluation using skewness and orthogonal quality metrics.

![Mesh Quality](images/mesh-quality.png)

### Boundary Conditions

This image shows the inlet, outlet, and wall boundary definitions used in the external flow domain.

![Boundary Conditions](images/boundary-conditions.png)

### Velocity Results

This image shows velocity vectors around the front wing after CFD simulation.

![Velocity Results](images/velocity-results.png)

### Pressure Results

This image shows pressure distribution around the front wing surface.

![Pressure Results](images/pressure-results.png)

## 9. Skills Demonstrated

This project demonstrates the following engineering skills:

* Computational Fluid Dynamics
* Aerodynamic analysis
* ANSYS Fluent simulation
* External flow analysis
* Mesh generation
* Mesh quality evaluation
* Boundary condition setup
* Turbulence modeling
* Standard k-epsilon model application
* Velocity vector interpretation
* Pressure contour interpretation
* CFD post-processing
* Engineering result analysis
* Technical report preparation

## 10. Project Files

The full project report is available in the `report/` folder:

[View Full Project Report](report/F1-Front-Wing-CFD-Analysis.pdf)

## 11. Conclusion

This project helped me understand the complete CFD workflow for an aerodynamic component, starting from geometry preparation and meshing to Fluent setup and post-processing.

Through this project, I practiced external flow analysis, mesh evaluation, turbulence model selection, boundary condition definition, and interpretation of velocity and pressure results for an F1 front wing.

## Author

Mohamed Osman
Mechanical Engineering
