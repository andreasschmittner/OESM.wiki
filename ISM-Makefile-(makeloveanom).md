The ISM makefile contains flags that create the ice model executable.

| FLAG        | Explanation | Default Value |
| ----------- | ----------- | --------------|
| -DOCFACMULT=1.2 | is a crude multiplier for all calculated sub-ice oceanic melt rates. | 1 |
| -DENHANCESHEET=0.5 | flow coefficient (overall factors multiplying the ice velocities) for SIA (shearing), | 1 |
|                    | which is the dominant mode of flow in the interiors 
| -DENHANCESHELF=0.7 | flow coefficient as above but for SSA (stretching), | 1 |
|                    | which is the dominant mode of flow in the floating shelves | |

