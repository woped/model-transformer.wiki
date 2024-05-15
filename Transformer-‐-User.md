The following documentations shows the basic transformation behaviour and constraints.
For this the supported elements and transformation rules will be shown.



# BPMN transformation 
The following sections will show which elements will be transformed to which petrinet element.

## BPMN Input constraints


## Mapping To Petrinet
### Supported Elements
| BPMN | Petrinet |
| --- | --- |
| ![bStart](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/6516bcf6-5a8e-45c0-92e8-f8a1493fa961) | ![pStart](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/8c1e382b-a023-4bfc-97f9-9be7a4796aaa) |
|![bEnde](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/05531cac-1f4a-401e-8981-f6115e08542e)| ![pEnde](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/145221c5-457e-41be-94c9-0cbddf4458ea)|
| ![BTask](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/d8d396a5-35f5-404c-9173-f8e8989ac492) | ![PTask](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/9e0bce7e-f004-41d9-afb4-7d165715d8e5) |
| ![bProcess](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/5ccdc2df-a531-4b1d-be67-71511d3c80b1)| All child elements in the process and possible subprocesses will be extended and added to the parent. See an example under this table. |
|![bANDJ](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/7f86893e-4d72-49b8-aa06-10ec91d095a0) |![pANDJ](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/10f5ac9b-fb91-4836-b7d1-d2d44e856c8d) |
|![bANDS](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/baed4f80-83ed-436e-9009-c2dbd698852b) |![pANDS](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/53752dc5-6ec5-4cb4-b602-793a153f9af5) |
|![bXORJ](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/6e4202a2-8b13-43e2-9781-670297b82d42) |![pXORJ](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/ca1802d4-4a23-4148-9692-6239d3ac6c50) |
|![bXORS](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/83efb83d-a7b9-428c-91ec-e117cba4ebd1) |![pXORS](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/b9b1691d-0c85-4b6e-8484-eb8c46435446) |
|![bORJ](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/4c471104-3ce0-40ce-8ff7-6a93b8c47c1f)| There are no equivalent mappings for OR Gates. OR Gates will be replaced with a combination of AND and XOR Gates before the actual transformation and this new elements will be transformed with the rules described above. Beware that the replacement is using a heuristic which could fail for too complex diagrams. See an example under this table.|
|![bORS](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/c68218e6-5a33-4f5c-92b3-3ab10c666035)| See above. |

Example for the above mentioned extending of a subprocess and the target Petrinet:

![diagram](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/1b61bdcb-0514-4641-bc9a-e80d42dc7b44)

![exp](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/98d0e7e2-7d92-4887-8c45-4c2a6648d40b)

Example for the above mentioned handling of OR-Gateways:

![diagram (1)](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/a27dd78e-8adb-4618-9578-2a86c8c91f4c)

![e](https://github.com/Niyada/bpmn-pnml-transformer-poc/assets/61935265/66bfbb9c-c0a6-490e-9fbb-0faa09fbba70)

### Unsupported Elements

### Ignored Elements

## To Workflow net

## Workflow extension

# Petrinet transformation

## Petrinet Input constraints


Compared to the BPMN to Petrinet transformation nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements.
Because of that the rules and constraints are simpler.


![assets localtest](assets/bpmn_to_pnml_OR_Petrinet.png)

