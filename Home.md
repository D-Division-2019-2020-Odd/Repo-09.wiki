# ENGINEERING EXPLORATION

#  D DIVISION (GROUP NUMBER-9)
## GROUP MEMBERS-

### 1)SHASHANK DESHPANDE
### 2)GOUTAM M
### 3)RAMESH P
### 4)DILAWAR C

# PLASTIC WRAPPING MACHINE



##[plastic wrapping machine ]
(https://youtu.be/TbeDCb393Dc)
 

The manufacturing industry is planning to automate the process of wrapping the end product with a machine.Typically wrapping is done with plastic sheets.

 ##  Introduction

A Chinese factory currently packages a variety of paper-clips into small boxes.
Their means of operation is a group of about twelve women who do the job manually.
The women stand around a table and take unfolded paper-clip boxes from a common pile.
They proceed to fold the boxes, load one hundred clips into each, and pass them on for
shipping. They package an estimated 70,000 boxes of paper-clips every day.
There are several types of boxes for several types of paper-clips. The dimensions
of each type vary slightly, but they are all of similar shape. The most common
dimensions of a folded box are 55 x 38 x 20 millimeters in length, width, and height
respectively. The pictures below show one type of box in its partially folded and
completely folded states.

## TASK SPECIFICATIONS

From the beginning of our project, we constrained our design with seven task
specifications. They are listed below.
1. Machine is to be composed of conventional mechanisms
2. Machine is to open box from initial flat position to open position.
3. Machine is to fold and interlock bottom box tabs.
4. Machine is to neatly load one hundred (+/- 1) paper-clips into each box.
5. Machine is to fold and close top box tabs.
6. Machine is to package boxes of paper-clips as quickly as possible.
7. Machine is to cost less than its performance equal in human workers

##  Background Research

The background research for this project occurred in three stages. We first
researched preexisting designs to gain an understanding of commercially available box-
folding solutions. After completing a preliminary design and determining the mechanism
would be primarily linkage based, it became paramount to find a motor that would be
able to drive the linkages and accurately pause at predetermined angle steps. The final
stage occurred when it became obvious that the folding and loading processes must take
place at different locations. This realization forced us to consider different conveying
options to transport the partially folded boxes.
Researching automated package assembling devices has opened our eyes to the
reality that very few designs for complex box folding exist. To gain an understanding of
solutions currently being implemented in industry, we have looked at box folding
apparati by Kluge; in particular the Small Box Automated Folder/Gluer. This machine is
designed to fold a box that most closely resembles the box the paperclip factory currently
uses. We dissected the processes of this machine and analyzed each of them. When the
process is broken down and analyzed on a process flow diagram, it’s easy to discern that
the whole operation is just a combination of two folding methods, hook and plow. Hook
folding is the simple process of using hooks, usually attached above the conveyor system,
to catch on flaps of an unfolded box and force them in the opposite direction from which
the stock is fed. This folding technique is commonly used to fold smaller flaps and flaps
that interlock to keep the box held in place. The second technique, plow folding, is a
process in which flaps are fed into a ramp and forced in the opposing direction. In this
process the box needs to be held in place. This is done by plow shoes. This technique of
box folding is usually reserved for large sections of the unfolded cardboard box or
sections that need to be folded over each other.

## Methodology & Design Description

This section of our report explains the detailed structure of our project. More
specifically, it will detail how we broke the process down into several discrete operations
and required motions and designed our machine accordingly.


## STEPS OF OUR DESIGN




Unlike the simpler boxes processed by existing automated packaging machines,
our boxes require complex folds and several different types of folds. The complexity and
variation of the types of necessary folds call for the folding mechanisms to be very
precise. A machine comprised of precise path generating linkages will not be able to
handle all the various box types and sizes without adjustment. We decided to design for
one type of paper-clip box for this reason. Because of the boxes’ similar shape,
interchangeable parts on the mechanisms can be designed to tailor them to the different
boxes. We chose to design the machine for the most common box.

In order to clearly define the structure of our machine’s process, we decided to
break the entire process into four “stages.” The purpose of the distinction is to help our
team isolate each required function and design its respective solution in the most
appropriate way. When we defined the four stages, we set the goal of designing one

15
mechanism to handle each stage. When all four mechanisms were designed, we
integrated them all into one machine.

 
## Stage 1 – The Initial Fold

Our team defines the initial folding operation (fold 1 in Table 1) as stage 1. The
initial folding operation is the transformation of the paper-clip box from the flat, 2-D
state in which the factory receives it to an open, 3-D position. This initial 90-degree fold
must be made before the subsequent stages can take place.
The stage 1 mechanism has four necessary functions. They are:
1) To receive the unfolded box from an outside mechanism such as a friction feeder.
2) To support the box in an upright position while it is being manipulated.
3) To unfold the box from its flat position to a 3-D configuration.
4) To hold the 3-D box in place after the stage 1 manipulation so that the stage 2
mechanism can fold the bottom tabs.

## Stage 2 – Folding the Bottom Tabs

The stage 2 mechanism has two required functions. They are:
1) To fold the four bottom tabs of the box.
2) To clear the area below the box after folding the bottom tabs so that it can drop
down to the conveyor for transportation to stages 3 and 4.
The stage 2 mechanism must be capable of three linear motions, one for each of the side
tabs and one for the back tab. It must also be capable of a circular motion which will
manipulate the bottom front tab into its locked position. Aiming for simplicity of design,
we wanted to design a solution for stage 2 with as few mechanisms and motors as
possible.
A solution to the linear motion is possible using linear actuated pneumatic
cylinders, but each cylinder would require its own supply and timing device. Some

18
graphical synthesis and link length calculations proved that all four motions could be
accomplished by one crank-slider linkage driven by either a step motor or a low-speed
motor with an activation / deactivation switch.
We assigned lengths of 30 mm and 70 mm for the crank and coupler respectively.
The lengths of the other two links that connect the side folding sliders must be calculated
so that they don’t come into effect until after the back tab has been folded.

## STAGE 3  - Paper-Clip Loading

The stage 3 mechanism has three necessary functions. They are:
1) To secure the box under the loading funnel and the stage 4 mechanism.
2) To load 100 paper-clips into the box
3) To apply vibration to the box to settle the paper-clips
The required motions of the stage 3 mechanism are the vertical motion of the
loading funnel. The funnel, which is situated directly above the box when it is secured
between the inclined planes, moves vertically down until its end fits inside the box.
Springs which attach to the sides of the mold made up of the inclined planes are used to
apply vibration to the box. The vibration serves to settle the clips as they are loaded into

the box for an even arrangement which allows the top to be shut easily. Finally, the front-
side of the mold which contains the box in its stage 3 position must open to allow the box

to move on after the stage 4 mechanism folds the top tabs of the box. In all, there are
three required motions. They are:
1) The vertical motion of the loading funnel.
2) The vibration of the springs.
3) The opening / closing of the front gate.
These motions each warrant their own solution since they are actually separate
mechanisms.



##  STAGES 4   – Folding the Top Tabs
 mechanism has one required f It is:
1) To fold the top tabs of the box.
Even though there is only one function required of the stage 4 mechanism, its required
motions proved to be somewhat complex. The required motions are:
1) Linear Motion
2) Guided Circular Motion
The symmetrical side tabs require the same type of motion as the symmetrical side tabs
on the bottom of the box. These motions are easy to achieve with a mechanism similar to
the one used in stage 2. The top back tab required circular motion like the interlocking

21
bottom tab, but this time the folding operation is more complex. The creased portion of
the top back tab must fit between the front side of the box and the front-most sides of the
folded top symmetrical side tabs. A hook mechanism similar to the one used in stage 2 is
necessary, except the creased portion of the top back tab must be guided into place


## Chapter 4 - Results
Having decided which mechanisms to use for each stage, we synthesized them
primarily through graphical means, using Pro/ENGINEER and SolidWorks. In the
following pages, we will detail the results we achieved and the final mechanisms we
designed for each stage. After the design results for each stage are laid out, the entire
machine will be shown
