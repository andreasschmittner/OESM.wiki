The ISM makefile contains flags that create the ice model executable. If a value different from the default value is desired it needs to be included in the makefile.

| FLAG        | Explanation | Default Value |
| ----------- | ----------- | --------------|
| -DOCFACMULT=1.2 | is a crude multiplier for all calculated sub-ice oceanic melt rates. | 1 |
| -DENHANCESHEET=0.5 | flow coefficient (overall factors multiplying the ice velocities) for SIA (shearing), which is the dominant mode of flow in the interiors | 1 |
| -DENHANCESHELF=0.7 | flow coefficient as above but for SSA (stretching), which is the dominant mode of flow in the floating shelves| 1 |
| -DLOVECLIP | needed for coupling | |
| -DLOVEANOM | needed for coupling | |
| -DRACANTOBS | use "observations" from RACMO model to drive ISM surface climate | | 
| -DATMOSDTRACMO=2.4 | adjust RACMO temperatures by a constant value | 0 |
| -DNOLHSCROSS | no effect of SSA stretching stresses on driving stress (can be turned on to increase stability) | |
| -DNOSOFTCROSS | no strain-softening interactions between SSA and SIA (can be turned on to increase stability) | |
| -DADAPTDT | adaptive time stepping (can help improve stability) | |



