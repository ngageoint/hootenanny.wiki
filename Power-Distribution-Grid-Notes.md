# Definitions

https://taginfo.openstreetmap.org/

## Directly related to power lines

* **cables** - Number of electrically separated power-carrying conductors in a power line
* **circuits** - Number of electrical circuits in a power line or cable connection
* **frequency** - wouldn't this always be 120hz? (have seen some with 60hz)
* **location** - overhead or underground
* **power=line** - High-voltage power lines used for power transmission, supported by towers/pylons, or in some places or situations, by poles
* **power=cable** - An insulated cable carrying power, such as transmission or distribution cables under roads and sea cables. Opposite of uninsulated power=line.
* **power=minor_line** - Lines forming the distribution grid (100-120/220-240 to about 45 kV), usually carried by single poles.
* **voltage** - range from 10's of kV to 100's of kV
* **wires** - Number of wires per power cable. "single" (1), "double" (2), "triple" (3) or "quad" (4).

## Less important for identifying power lines

* **power=converter** - A device to convert power between alternative and direct current often, but not only, over high voltage networks
* **power=pole** - A single (often wooden or concrete) pole carrying low voltage, medium voltage, or high voltage lines (usually of the subtransmission level, up to 161,000 volts). Usually composed of the pole itself and cross-arms, or only the pole, with insulators placed on the pole itself.
* **power=tower** - For towers or pylons carrying high voltage electricity cables. Normally constructed from steel latticework.
* **power=generator** - A '''device''' converting kind of power to another.
* **power=substation** - A place to step up and down voltage and transform power to suit transmission or distribution needs over a network

## Not that important for identifying power lines

* **power=portal** - Power supporting structure composed of vertical legs with cables between them attached to a horizontal crossarm
* **power=transformer** - A static device for stepping up or down electric voltage by inductive coupling between its windings. Large power transformers are typically located inside substations
* **power=switch** - A device which allows operators to power up & down lines and transformer in substations or outside.
* **power=busbar** - Lesser used tag for busbars within a switchyard
* **power=plant** - Places where power (electricity, heat, cold water, biogas...) is produced with power=generator help.
* **power=catenary_mast** - catenary mast supporting system of overhead wires used to supply electricity to electrically powered vehicle equipped with a pantograph
* **power=cable_distribution_cabinet**
* **power=terminal** - A power terminal ends an overhead power line on a building, as for connecting it to an indoor substation for instance
* **power=compensator** - A static power device used to ensure power quality and network resilience.
* **power=insulator** - Power insulator linking a power line to a support
* **line=bay** - A bay connects an incoming circuit to a busbar assembly.
* **line=busbar**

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
