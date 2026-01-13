# Project Plan

## Scope of the work

### Features and functionalities to be implemented

- Basic components  
- Graphical user interface  
- Save/Load from file  
- RMS voltage and current calculations
- Sinusoidal voltage sources
- Dependant sources
- Abstraction of circuits into blocks

### How is the program used

- GUI mode  
  - Launch the GUI executable  
  - Create a new circuit or open an existing one from a file  
  - Place components on the canvas, connect their terminals and edit parameters  
  - Choose simulation type (DC / Transient) and set it's parameters  
  - Start the simulation, monitor progress and inspect node and component values  
  - Save the circuit or export the results

![Mockup](pics/mockup.png)  
	Mockup of GUI

### How does the program work

- Read input  
    
  - The GUI or a netlist parser builds a Circuit: a list of Components and Nodes (node 0 \= ground).


- Build equations  
    
  - Each Component "stamps" its contribution into the global system  
  - Voltage sources and dynamic elements add extra variables as needed.


- Solve  
    
  - DC: assemble and solve the system to get ready-state node voltages  
  - Transient: advance time in steps, update the dynamic element models while asssembling and solving in each step


- Store and postprocess  
    
  - Record voltages and currents per step

## High level structure of the software

![Class Structure](pics/luokkakaavio_edit.png) 
Overview of the class inheritance and structure

- core/  
    
  - Circuit.hpp  
  - Node.hpp  
  - Component.hpp  
  - Resistor.hpp


- sim/  
    
  - Solver.hpp


- io/  
    
  - NetListParser.hpp


- gui/  
    
  - MainWindow.hpp  
  - Canvas.hpp

## External Libraries

- QT \- GUI Toolkit  
- odeint \- ODE integrators  
- Catch2 \- Unit testing framework  
- Eigen \- Linear Algebra

## Detailed plans for sprints

- Sprint 0: Project setup (29.9. \- 10.10.)  
    
  - Goal  
      
    - Clarify the scope of the project and group practices

    

  - Deliverable  
      
    - Finish this project plan


- Sprint 1: Tools and frameworks (13.10. \- 24.10.)  
    
  - Goal  
      
    - Basic build infrastructure plus placeholder code so that the project compiles

    

  - Deliverable  
      
    - Placeholder templates for classes  


- Sprint 2: Initial implementation (27.10. \- 7.11.)  
  - Goal  
    - Initial features implemented, interacts with user. Makes use of the selected libraries.  
  - Deliverable  
    - Circuit, Simulator and GUI working on a basic level. Update issue board  
- Sprint 3: Features complete (10.11. \- 21.11.)  
    
  - Goal  
    - Main features implemented and further big modifications should not be done after this sprint.  
  - Deliverable  
    - All features implemented. Update issue board


- Sprint 4: Finalization (24.11. \- 5.12.)  
    
  - Goal  
    - Finish project documentation. Test the software and document the tests. Fix bugs and if they persist document them  
  - Deliverable  
    - Everything pushed to git.  
        
- Final Demos: 8.12. \- 12.12.