Flat data structure 

Drafting v1
1. [/taxonomy](#taxonomy)
1. [/care](#care)
1. [/locations](#locations)
1. [/ethnobotany](#ethnobotany)


***

### taxonomy
| Key  | Value |
| :-----------: | :-----------: |
| key  | PK  |
| hawaiiana  | str  |
| common  | str  |
| scientific  | str  |
| nickname  | null:str  |
| type  | str  |
***

### care
| Key  | Value |
| :-----------: | :-----------: |
| key  | PK |
| plantingDepth  | varchar(255) |
| lightPreference  | sun/shade |
| habitat  | str  |
| water  | str  |
| wateringSchedule  | null:str  |
| soil  | str  |
| growHeight | varchar(255) |
| hardinessZone  | str  |

***

### locations
| Key  | Value |
| :-----------: | :-----------: |
| key  | PK |
| growLocations  | {array} |
| foundNear  | {array} |

***

### ethnobotany
| Key  | Value |
| :-----------: | :-----------: |
| key  | PK |
| medicinal  | {array} |
| craft  | {array} |
| food | {array} |