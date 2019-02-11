Hugo: DCR og ITU (PostDoc) R&D

Rasmus: Student Helper (ITU) 

Søren Debois: ITU guy

Morten: CEO at DCR Solutions


The project:
Quality over quantity. 

We need to understand a bit of DCR, but that is not the main focus of the project. 
Open Case Manager is a lightweight solution that can run DCR inside other projects. They want to insert Open Case Manager into the processes kommuner already use.

Syddjurs' system is so old, that it can't be connected to this, so we will have to make a small client on the side that can do this. 

Personal Cases are cases you created, Tasks are tasks assigned to this person. Unassigned task problem?

We don't need to address all these role problem, somebody else is already doing this. 

Instance page:
Phases in the top, title of the case, tasks (Green marker, executed before. Blue marker, must do, deadline. Checkmark), external ID and link to another system. 

Architecture:
ASP.NET Razor.
We will use the DCR Process engine as a service in the cloud. 
Green, don't touch this, external. 

Phase 1:
Understand DCR

Is this a good way to do this? Analyze, whether this solution is correct. 

What about tasks not assigned to anyone?

See slides.

Phase 2: 
How will we develop this dashboard, once we understand DCR.

Overview of all children, specific children, cases affecting each other, how to display this.


Phase 3: 
Early in the phase present the solution to Syddjurs. 


DCR Graphs:

Has:
 - Title
 - State (isAccepting)
 - Phases
 - Events (pending, enabled, deadline, titles, description, responsible) (How to present this)


Dynamic Condition Response: DCR
Construct a roadmap based on a (law)text. 
Activities are tied to roles. 

Map a behaviour based on text description. The processes will be compliant with the law. 

Yellow is read in reverse: Manager approves after an employee fills out an expense report. 

