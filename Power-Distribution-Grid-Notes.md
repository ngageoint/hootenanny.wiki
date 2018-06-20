# Definitions

* https://wiki.openstreetmap.org/wiki/Power
* https://taginfo.openstreetmap.org/

## Directly related to power lines

* cables
* circuits
* frequency
* location
* power=line
* power=cable
* power=minor_line
* voltage
* wires

## Less important for identifying power lines

* power=converter
* power=pole
* power=tower
* power=generator
* power=substation

## Not that important for identifying power lines

* power=portal
* power=transformer
* power=switch
* power=busbar
* power=plant
* power=catenary_mast
* power=cable_distribution_cabinet
* power=terminal
* power=compensator
* power=insulator
* line=bay
* line=busbar

Additional info: 

https://en.wikipedia.org/wiki/Overhead_power_line
http://www.science.smith.edu/~jcardell/Courses/EGR220/ElecPwr_HSW.html
https://www.quora.com/What-is-a-basic-difference-in-single-and-double-circuit-power-transmission-line

## Summary (as I understand it so far):

* A power line can carry multiple physical cables (and usually does to support higher voltages).  
* The power line may be made up of multiple circuits (carrying the same voltage?), which helps with maintenance.
* A power cable can be made up of multiple wires, which is related to the properties of the wire material used.
* Voltages range from 100s of thousands of volts down to 10s of thousands of volts before being stepped down to 120V/240V home usage.
* Substations step up the voltage from the power plant for long transmission and then smaller substations or transformers step it down for home use.  
* For overhead cables, step down occurs with transformers on the pole.  For underground cables, step down occurs with transformers on the ground.
* Underground cable is more costly and, therefore, less common the overhead lines.

# Status Field Usage

* energy dot info - Construction, Existing, Planned
* ca gov - Closed, Operational, Proposed
* eia - IN SERVICE, INACTIVE, NOT AVAILABLE, PROPOSED, UNDER CONST

Standardized to:
* closed
* construction
* existing
* operational
* not available
* planned
* proposed

Will drop status=planned and status=proposed before manual matching
