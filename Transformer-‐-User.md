The following documentation shows the basic transformation behaviour and constraints.
For this the supported elements and transformation rules will be shown.


# BPMN transformation 
The following sections will show which elements will be transformed to which petrinet element.

## BPMN Input constraints

## Mapping To Petrinet
### Supported Elements
| BPMN | Petrinet |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.png)  | ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.png) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bEnde.PNG) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pEnde.PNG) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/BTask.png) | ![alt text](assets/transformer_user/bpmn_to_petrinet/PTask.png)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.PNG)  | All child elements in the process and possible subprocesses will be extended and added to the parent. See an example under this table.|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.PNG) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDS.PNG)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDJ.PNG) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDJ.PNG)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.PNG) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORS.PNG)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORJ.PNG) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORJ.PNG)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bORJ.PNG)  | There are no equivalent mappings for OR Gates. OR Gates will be replaced with a combination of AND and XOR Gates before the actual transformation and this new elements will be transformed with the rules described above. Beware that the replacement is using a heuristic which could fail for too complex diagrams. See an example under this table. |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bORS.PNG) | See above. |

Example for the above-mentioned extending of a subprocess and the target Petrinet:

![alt text](assets/transformer_user/bpmn_to_petrinet/Subprocess_BPMN.svg)

![alt text](assets/transformer_user/bpmn_to_petrinet/Subprocess_extend_Pertrinet.png)


Example for the above-mentioned handling of OR-Gateways:

![alt text](assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg)

![alt text](assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.png)

### Unsupported Elements

### Ignored Elements

## To Workflow net

## Workflow extension

# Petrinet transformation

## Petrinet Input constraints


Compared to the BPMN to Petrinet transformation nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements.
Because of that the rules and constraints are simpler.