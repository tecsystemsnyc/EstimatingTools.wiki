# Estimating Tools Overview


# Model Hierarchy

Let's start with a picture:



![System Hierarchy](https://github.com/tecsystemsnyc/EstimatingTools/blob/master/Wiki%20Images/System%20Hierarchy.png)

This is the basic structure of a System, which contains most of the scope you would be creating for a bid. In the diagram above you will see that a System contains an Equipment, Controller, Panel, and Miscellaneous Cost. A real system would have a list of each of these items (for example 2 Equipment, 3 Controllers, 2 Panels, and 4 Miscellaneous Costs). 

A System is meant to encapsulate the control scope for a physical system as described in the sequence of operations. Let's say our sequence details a hot water system complete with control of boilers, pumps, and heat exchangers. The sequence also calls for hot water system points to be brought back to the BMS. We might do the following:

- Create a System object to contain all the parts of the hot water system
  - Add an Equipment object for each of the pumps in the hot water system
    - Add a Point object for start/stop/status to the pump Equipment object
      - Add a Device object for a current sensing relay to the start/stop/status Point object
      - Add an IO object for start to the start/stop/status Point object
      - Add an IO object for stop to the start/stop/status Point object
      - Add an IO object for status to the start/stop/status Point object
  - Add an Equipment object for each of the boilers in the hot water system
    - Add Point objects with devices and IO (such as above) for the boiler Equipment objects
  - Add an Equipment object for each of the heat exchangers in the hot water system
    - Add Point objects with devices and IO (such as above) for the heat exchanger Equipment objects
  - Add an Equipment object for hot water system points (we'll get back to this)
    - Add Point objects for each of the hot water system points the sequence calls for
      - Add Device Objects to their respective Point objects
      - Add IO objects to their respective Point objects

