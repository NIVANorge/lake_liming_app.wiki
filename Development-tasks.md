# Development tasks

*The text below is copied from the proposal document*. 

The project is expected to start during **February 2023** and be completed before the summer vacation (i.e. by the end of **June 2023**). Assuming the project starts in mid-February, the total duration is around **20 weeks**. An approximate timeline is shown [here](https://github.com/NIVANorge/lake_liming_app/wiki#development-tasks) and the main Tasks are outlined below.

## Task 1: Wireframing

_**Completed:**_ Week 2.

_**Deliverable:**_ Initial sketches of application layout, user options, inputs and outputs.

This task will define the user inputs (data templates etc.), user options (e.g. buttons in the interface) and application outputs (tables, plots, report structures etc.). The work will involve close collaboration with Miljødirektoratet and Rådgivande Agronomar AS to ensure all necessary options are included, but without making the interface too cluttered or complicated. A minimal solution will be implemented quickly and then refined iteratively based on feedback.

## Task 2: Procedural framework 

_**Completed:**_ Week 6.

_**Deliverable:**_ Documentation of the calculation procedure, equations and theoretical background.

In collaboration with Rådgivande Agronomar AS, the scientific basis for the calculations identified as necessary in Task 1 will be reviewed. The aim is to produce a written procedure or flow chart defining which calculations need to be implemented in which parts of the application (for example, “_When button X is clicked, the following equations are evaluated using input data from A, B and C_”). This procedure will later form the basis for the algorithmic framework (Task 3). If necessary, additional help may be required from e.g. Espen Enge or Atle Hindar. Note that funding for this is not included in the budget.

A GitHub Pages website will be created to contain all documentation for the new application, including a written description of the calculations and their scientific basis.

## Task 3: Algorithmic framework

_**Completed:**_ Week 10.

_**Deliverable:**_ Prototype calculations implemented in code.

The procedural framework from Task 2 will be translated to code, including writing functions (and, where possible, tests) for each of the main steps in the calculation procedure. This Task will not create a functional web application (see Task 4) but will instead provide the “backend” code required to underpin the user interface. Results will most likely be presented as scripts or code “notebooks”, each exploring, testing and illustrating different parts of the workflow.

All notebooks and scripts will be added to GitHub and linked from the documentation to ensure the development process is as transparent as possible.

## Task 4: Prototype application

_**Completed:**_ Week 14.

_**Deliverable:**_ Prototype application deployed in the cloud.

The first complete version of the application will be packaged within a Docker container and deployed online, either within NIVA’s own cloud infrastructure or hosted by a third-party provider. The application will be made available for user testing, including transferring old datasets to the new input template(s) and checking that results are consistent with previous approaches. Bugs and potential enhancements will be documented on the project’s Issue Tracker on GitHub, where they can be traced and fixed. User feedback will be incorporated where possible, although within the programming framework proposed there are limitations regarding what is feasible.

## Task 5: Update workflow

_**Completed:**_ Week 16.

_**Deliverable:**_ Script(s) for updating the database

The database underpinning the application is assumed to be “static” but will nevertheless require updating occasionally (e.g. annually) as new lime products reach the market. Scripts will be provided to streamline the process of updating the application’s core data when necessary. Costs for running the update procedure in the future – as well as other maintenance costs – are not included in the budget presented here and must be considered separately. Maintenance costs are expected to be small.

## Task 6: Documentation, testing and iterative improvement

_**Completed:**_ Week 20.

_**Deliverable:**_ Finished application available online, together with code, documentation and tests

The final version of the application will be made available online, together with the source code, documentation and development workflow (tests, example datasets, code notebooks etc.).

