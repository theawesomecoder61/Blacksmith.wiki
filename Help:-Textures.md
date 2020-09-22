# Help: Textures
This page serves to answer common questions about textures. The information on this page serves as a rule-of-thumb, since shaders (namely skin shaders) use textures differently. Information provided by MediAsylum on the Blacksmith Discord server. He deserves all the credit!

## Recommended Software
- Photoshop
- texconv

## Odyssey
### NormalMaps
| Channel | Extract Separately? | Information                                   |
|---------|---------------------|-----------------------------------------------|
| R       | N                   | \-                                            |
| G       | N                   | \-                                            |
| B       | N                   | if filled with black, fill instead with white |
| A       | Y                   | Glossiness Map                                |

## Origins
### NormalMaps
| Channel | Extract Separately? | Information                                   |
|---------|---------------------|-----------------------------------------------|
| R       | N                   | \-                                            |
| G       | N                   | \-                                            |
| B       | N                   | if filled with black, fill instead with white |
| A       | Y                   | Glossiness Map                                |

### Mask1Maps
| Channel | Extract Separately? | Information |
|---------|---------------------|-------------|
| R       | ?                   | \?          |
| G       | ?                   | \?          |
| B       | ?                   | \?          |
| A       | ?                   | \?          |


### Mask2Maps
| Channel | Extract Separately? | Information                     |
|---------|---------------------|---------------------------------|
| R       | Y                   | Dirt Map                        |
| G       | Y                   | Hair Mask, used as SSS amount   |
| B       | Y                   | Dirt Map                        |
| A       | N                   | \-                              |

## Steep
### Mask1Maps
| Channel | Extract Separately? | Information |
|---------|---------------------|-------------|
| R       | Y                   | Glossiness  |
| G       | N                   | \-          |
| B       | N                   | \-          |
| A       | N                   | \-          |