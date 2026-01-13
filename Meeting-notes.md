git# Meeting Notes

In this file, you should keep notes of your project meetings.
In each meeting, you are required to discuss:

1. What each member has done?
2. Are there challenges or problems? Discuss the possible solutions
3. Plan for the next steps for everyone
4. Deviations and changes to the project plan, if any

# Meeting 7.10.2025 10:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Created tentative project plan, mockups and diagrams for circuit simulator app. Thought about how we should move forward.

## Challenges

1. Figure out class structure and how classes interact with each other.
2. How should solving of the circuit work.
3. How to move forward as a group.

## Actions

Decided to meet once more this Friday to work on the project.

> Please reflect these action decisions in your git commit messages so that
> your group members and advisor can follow the progress.

## Project status

Planning stage, nothing concrete yet.

### TODOs

Finish plan.

# Meeting 10.10.2025 10:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Finished project plan, discussed with assistant on what features to implement and current progress.

## Challenges

1. Figure out class structure and how classes interact with each other.
2. How should solving of the circuit work.

## Actions

We will start working on the code in some capacity:
Everyone: Consider how classes interact and what methods are needed.
Jaakko: Starts work on interface.
Max: Starts work on Component class and its subclasses.
Noa: Starts work on Circuit class.
Aapo: Starts work on Simulator class.

## Project status

Planning stage, nothing concrete yet.

### TODOs

Start working on code. 

# Meeting 28.10.2025 10:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed merging of improved simulator, current state of components, circuit and GUI. 

## Challenges

1. How should the netlist be created? Which class is responsible for creating a circuit from a netlist.
2. How should extracting of nodes from a circuit happen?

## Actions

Merge simulator into develop. Implement voltage and current sources more rigidly. Let circuit be in charge of extracting nodes. Keep working on GUI,
start work on save/load. Eventually start working on bonus point assignments, such as AC.

## Project status

Creating of all matrices basically works. GUI almost done. Components almost done. Circuit almost done.
Around 30% complete code-wise.

### TODOs

Work on actions.

# Meeting 6.11.2025 11:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed status of project with TA.

## Challenges

1. Figure out how to implement AC, saving and loading, and controlled sources.

## Actions

Implement steady-state AC analysis using complex numbers. Implement netlist parsing and controlled sources.

## Project status

Creating of all matrices basically works. GUI almost done. Components almost done. Circuit done.
Around 35% complete code-wise.

### TODOs

Work on actions.

# Meeting 6.11.2025 11:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed current state of project.

## Challenges

1. How to link circuit and GUI
2. What features should we still implement

## Actions

Implement steady-state AC analysis using complex numbers. Currently have small-signal op point AC analysis, maybe add actual AC sources. Implement netlist parsing and controlled sources. Link GUI to circuit elements.

## Project status

Creating of all matrices basically works. GUI working without actual simulator connection. Basic components done. Circuit done.
Around 40% complete code-wise.

### TODOs

Work on actions.

# Meeting 11.11.2025 12:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed current state of project.

## Challenges

1. How to link circuit and GUI
2. What features should we still implement

## Actions

Implement steady-state AC analysis using complex numbers. Currently have small-signal op point AC analysis, maybe add actual AC sources. Implement netlist parsing and controlled sources. Link GUI to circuit elements.

## Project status

Creating of all matrices basically works. GUI working without actual simulator connection. Basic components done. Circuit done.
Around 40% complete code-wise.

### TODOs

Work on actions.

# Meeting 20.11.2025 13:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed current state of project with TA.

## Challenges

1. Fix AC to work properly
2. Proper handling for singular circuits
3. Implement 
4. Component voltage losses for GUI

## Actions

Fix AC analysis and DC analysis. Implement feautres mentioned in challenges.

## Project status

Simulator in good state, small bugs. Netlist to be fully implemented. GUI works for DC.
Around 60% complete code-wise.

### TODOs

Work on actions.

# Meeting 1.12.2025 12:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed current state of project. 

## Challenges

1. Sine waves not yet done
2. Controlled sources have to be combined with current simulator
3. Ground node handling not yet implemented in user interface

## Actions

Work on challenges.

## Project status

All features implemented in some fashion.

### TODOs

Work on challenges.

# Meeting 5.12.2025 12:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Discussed current state of project with TA. 

## Challenges

1. Sine waves to be added to GUI
2. Slight mishandlings of matrices in dependent sources

## Actions

Work on challenges. Start work on documentation. Prepare for last commits.

## Project status

All features implemented in some fashion.

### TODOs

actions

# Meeting 8.12.2025 11:00

**Participants**:

1. Aapo Tynninen
2. Noa Lappalainen
3. Jaakko Lehto
4. Max Laine

## Summary of works

Worked on finishing up project.

## Challenges

1. Mishandlings of inductors in MNA matrices
2. Some components not working as intended in GUI
3. Slight issues in current controlled sources

## Actions

Fix said challenges. Write documentation and doxygen comments for project.

## Project status

Nearly finished, few bugs left to solve.

### TODOs

Fix bugs, write docs
