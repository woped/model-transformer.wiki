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


## Mapping To Petrinet
### Supported elements

| BPMN | Petrinet |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.svg) |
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

<image src="assets/transformer_user/bpmn_to_petrinet/Subprocess_BPMN.svg" style="width: 80vw"/>

Transformed Petri net:

<image src="assets/transformer_user/bpmn_to_petrinet/Subprocess_extend_Pertrinet.svg" style="width: 80vw"/>


Example for the above-mentioned handling of OR-Gateways:

BPMN:

<image src="assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg" style="width: 80vw" width="250"/>

Transformed Petri net:

<image src="assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.svg" style="width: 80vw" width="250"/>

<!-- ![alt text](assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg) -->

<!-- ![alt text](assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.svg) -->

### Unsupported Elements

### Ignored Elements

## To Workflow net

## Workflow extension

# Petrinet transformation

## Petrinet Input constraints

Compared to the BPMN to Petrinet transformation nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements.
Because of that the rules and constraints are simpler.