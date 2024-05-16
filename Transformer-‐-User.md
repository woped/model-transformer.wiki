The following documentation shows the basic transformation behaviour and constraints.
For this the supported elements and transformation rules will be shown.


# BPMN transformation 
The following sections will show which elements will be transformed to which petrinet element.

## BPMN Input constraints
BPMN diagrams have less semantic constraints compared to petrinets. 
As a result not all BPMN constructs can be converted to petrinets.
The input bpmn must adhere to the following constraints to allow the transformation:
- BPMN Standard 2.0
- syntactical correct XML e.g. only supported tags or fitting opening/closing tag names
- All gates that are opened should be closed. Depending on the complexity and used gates this may not be necessary but in certain cases the transformation could fail or be incorrect.
- Subprocess must have exactly one start and end event
- Multiple input or output flows are only allowed for gateways.
- Non supported elements as explained in following section are not allowed.


## To Petrinet
### Supported elements

| BPMN | Petrinet |
| --- | --- |
| <img width="400"/> ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bEnde.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pEnde.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/BTask.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pTask.svg)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.svg)  | All child elements in the process and possible subprocesses will be extended and added to the parent. See an example under this table.|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDS.svg)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDJ.svg)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORS.svg)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORJ.svg)  |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bORJ.svg)  | There are no equivalent mappings for OR Gates. OR Gates will be replaced with a combination of AND and XOR Gates before the actual transformation and this new elements will be transformed with the rules described above. Beware that the replacement is using a heuristic which could fail for too complex diagrams. See an example under this table. |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bORS.svg) | See above. |

Example for the above-mentioned extending of a subprocess and the target Petrinet:

BPMN:

<image src="assets/transformer_user/bpmn_to_petrinet/Subprocess_BPMN.svg" width="896"/>

Transformed Petri net:

<image src="assets/transformer_user/bpmn_to_petrinet/Subprocess_extend_Pertrinet.svg" width="896"/>


Example for the above-mentioned handling of OR-Gateways:

BPMN:

<image src="assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg"  width="896"/>

Transformed Petri net:

<image src="assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.svg" width="896"/>

### Not mentioned Elements

## To Workflow net

The following table shows additional transformation rules if Woped Workflow nets are used as a target.
Not mentioned elements are transformed with the same rules as BPMN to Petri net in the previous chapter.


| BPMN | Workflow net |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDSJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORSJ.svg) |

# Petrinet transformation

## Petrinet Input constraints

Compared to the BPMN to Petrinet transformation nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements.
Because of that the rules and constraints are simpler.

- Syntactically correct
- Semantically correct
- Subprocess must have at least one connected path from start to end
- Multiple input and/or output arcs from transition or place are only allowed if the node is to control the logic flow (the splitting node should not be a task with an associated action at the same time)



## Mapping To BPMN


| Petri net | BPMN |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.svg) <br> Zero incoming arcs |  ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.svg) |
|  ![alt text](assets/transformer_user/bpmn_to_petrinet/pEnde.svg) <br> Zero outgoing arcs | ![alt text](assets/transformer_user/bpmn_to_petrinet/bEnde.svg) |
|![alt text](assets/transformer_user/petrinet_to_bpmn/pSimplePlace.svg) <br> Exactly one in and outgoing arc | Will be removed. |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pSilentTransition.svg) <br> Silent transition | Will be removed. |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORS.svg) <br> More than one outgoing and/or incoming arcs | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDS.svg) <br> More than one outgoing and/or incoming arcs | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pTask.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/BTask.svg) |



Should the petri net contain woped specific workflow operators they will be handled with the following logic:

| Workflow net | BPMN |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDSJ.svg)|
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORSJ.svg)|
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pANDXOR.svg) | ![alt text](assets/transformer_user/petrinet_to_bpmn/pANDXOR.svg) |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pXORAND.svg) | ![alt text](assets/transformer_user/petrinet_to_bpmn/bXORAND.svg) |





