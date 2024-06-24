The following documentation outlines the basic transformation behavior and constraints. It details the supported elements and transformation rules.

# BPMN Transformation

The sections below explain which BPMN elements are transformed into which Petri net elements. The transformer allows choosing either a default Petri net or workflow net as the target. The supported elements depend on this choice.

## BPMN Input Constraints

While Petri nets have a mathematical foundation, BPMN diagrams have fewer semantic constraints compared to Petri nets. As a result, not all BPMN constructs can be easily converted to Petri nets and some may require specific constraints. The input BPMN must adhere to the following constraints to ensure a successful transformation:

- BPMN Standard 2.0
- Syntactically correct XML, e.g., only supported tags or matching opening/closing tag names
- All gates that are opened should be closed. Depending on the complexity and gates used, this may not always be necessary, but in certain cases, the transformation could fail or be incorrect.
- Subprocesses must have exactly one start and end event
- Multiple input or output flows are only allowed for gateways
- Unsupported elements are not allowed

## To Petrinet

### Supported elements

| BPMN | Petrinet |
| --- | --- |
| <img width="400"/> <img src="assets/transformer_user/bpmn_to_petrinet/bStart.svg" alt="BPMN Start Event"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pStart.svg" alt="Petrinet Start Event"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bEnde.svg" alt="BPMN End Event"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pEnde.svg" alt="Petrinet End Event"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/BTask.svg" alt="BPMN Task"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pTask.svg" alt="Petrinet Task"/>  |
| <img src="assets/transformer_user/bpmn_to_petrinet/bProcess.svg" alt="BPMN Process"/> | All child elements in the process and possible subprocesses will be expanded and added to the parent. See an example under this table. |
| <img src="assets/transformer_user/bpmn_to_petrinet/bANDS.svg" alt="BPMN AND Split"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pANDS.svg" alt="Petrinet AND Split"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bANDJ.svg" alt="BPMN AND Join"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pANDJ.svg" alt="Petrinet AND Join"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bXORS.svg" alt="BPMN XOR Split"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pXORS.svg" alt="Petrinet XOR Split"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bXORJ.svg" alt="BPMN XOR Join"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pXORJ.svg" alt="Petrinet XOR Join"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bORJ.svg" alt="BPMN OR Join"/> | There are no equivalent mappings for OR Gates. OR Gates will be replaced with a combination of AND and XOR Gates before the actual transformation, and these new elements will be transformed with the rules described above. Beware that the replacement uses a heuristic which could fail for overly complex diagrams. See an example under this table. |
| <img src="assets/transformer_user/trigger/bMessageEvent.svg" alt="Message Event"/> | <img src="assets/transformer_user/trigger/pNormalTransition.svg" alt="Normal Transition"/> |
| <img src="assets/transformer_user/trigger/bTimerEvent.svg" alt="Timer Event"/> | <img src="assets/transformer_user/trigger/pNormalTransition.svg" alt="Normal Transition"/> |

TODO: intermediateCatchEvent für message und time wird zu normaler transition transformiert

Example for Subprocess Expansion

BPMN:

<img src="assets/transformer_user/bpmn_to_petrinet/Subprocess_BPMN.svg" width="896" alt="Subprocess BPMN"/>

Transformed Petri net:

<img src="assets/transformer_user/bpmn_to_petrinet/Subprocess_extend_Pertrinet.svg" width="896" alt="Extended Subprocess Petrinet"/>

Example for Handling OR-Gateways

BPMN:

<img src="assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg" width="896" alt="OR Gateway BPMN"/>

Transformed Petri net:

<img src="assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.svg" width="896" alt="OR Gateway Petrinet"/>

### Supported Elements with Workflow Net Extensions

The following table shows additional transformation rules if WoPeD Workflow nets are used as a target. Elements not mentioned are transformed with the same rules as BPMN to Petri net in the previous section.

| BPMN | Workflow Net |
| --- | --- |
| ![BPMN Process](assets/transformer_user/bpmn_to_petrinet/bProcess.svg) | ![Workflow Subprocess](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) |
| ![BPMN AND Join](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg) | ![Workflow AND Join](assets/transformer_user/bpmn_to_petrinet/wfANDJ.svg) |
| ![BPMN AND Split](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) | ![Workflow AND Split](assets/transformer_user/bpmn_to_petrinet/wfANDS.svg) |
| ![BPMN XOR Join](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg) | ![Workflow XOR Join](assets/transformer_user/bpmn_to_petrinet/wfXORJ.svg) |
| ![BPMN XOR Split](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) | ![Workflow XOR Split](assets/transformer_user/bpmn_to_petrinet/wfXORS.svg) |
| ![BPMN AND-Split-Join](assets/transformer_user/bpmn_to_petrinet/bANDSJ.svg) | ![Workflow AND-Split-Join](assets/transformer_user/bpmn_to_petrinet/wfANDSJ.svg) |
| ![BPMN XOR-Split-Join](assets/transformer_user/bpmn_to_petrinet/bXORSJ.svg) | ![Workflow XOR-Split-Join](assets/transformer_user/bpmn_to_petrinet/wfXORSJ.svg) |
| <img src="assets/transformer_user/trigger/bMessageEvent.svg" alt="Message Event"/> | <img src="assets/transformer_user/trigger/pMessageEvent.svg" alt="Message Event"/> |
| <img src="assets/transformer_user/trigger/bTimerEvent.svg" alt="Timer Event"/> | <img src="assets/transformer_user/trigger/pTimerEvent.svg" alt="Timer Event"/> |
| <img src="assets/transformer_user/trigger/bTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/> | <img src="assets/transformer_user/trigger/pTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/> |
| <img src="assets/transformer_user/trigger/bTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> | <img src="assets/transformer_user/trigger/pTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> |
| <img src="assets/transformer_user/trigger/bSimpleLane.svg" alt="Swimlane"/> | <img src="assets/transformer_user/trigger/pSimpleResource.svg" alt="Trigger Resource"/> |
| <img src="assets/transformer_user/trigger/bUnkownLane.svg" alt="Unkown Lane"/> | <img src="assets/transformer_user/trigger/pUnkownResource.svg" alt="Unkown Resource"/>  |

TODO: intermediateCatchEvent für message und time wird zu transition mit toolspecific annotation transformiert
        IntermediateCatchEvent ->  (Task oder Gateway split)
        TriggerTransition -> Place -> (Transition oder operator)
    Falls neue Transition eindeutig zu folgender transition/split zugeordnet kann (kein anderer trigger/resource) werden Transitionen gemergt
        -> (Transition oder operator) mit Trigger ->

TODO: Swimlanes: Nur Usertasks in root prozess und in genesteten subprocesses werden zu transitionen mit resource annotation transformiert

### Unmentioned Elements

The transformation rules shown above include only a subset of all possible BPMN elements. Many BPMN elements cannot be transformed because there are no equivalent elements in the Petri/workflow net standard. This includes elements that are part of the control flow, such as ExtensionElements or BusinessRuleTasks. If such an element is encountered the transformation will fail.

There are also elements like TextAnnotations that are not part of the control flow. While these elements cannot be transformed, they can be ignored without affecting the basic function of the BPMN diagram.

# Petrinet Transformation

## Petrinet Input Constraints

Compared to the BPMN to Petrinet transformation, nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements. Because of this, the rules and constraints are simpler.

- Syntactically correct
- Semantically correct
- Subprocesses must have at least one connected path from start to end
- Multiple input and/or output arcs from transitions or places are only allowed if the node is used to control the logic flow (the splitting node should not be a task with an associated action at the same time)

## Mapping to BPMN

| Petrinet | BPMN |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.svg) <br> Zero incoming arcs |  ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pEnde.svg) <br> Zero outgoing arcs | ![alt text](assets/transformer_user/bpmn_to_petrinet/bEnde.svg) |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pSimplePlace.svg) <br> Exactly one incoming and outgoing arc | Will be removed. |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pSilentTransition.svg) <br> Silent transition | Will be removed. |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORS.svg) <br> More than one outgoing and/or incoming arc | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDS.svg) <br> More than one outgoing and/or incoming arc | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pTask.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bTask.svg) |
| <img src="assets/transformer_user/implicitTask/pTaskAndSplit.svg" alt="Task and Split"/> | <img src="assets/transformer_user/implicitTask/bTaskAndSplit.svg" alt="Task and Split"/>  |
| <img src="assets/transformer_user/implicitTask/pTaskAndJoin.svg" alt="Task and Join"/> | <img src="assets/transformer_user/implicitTask/bTaskAndJoin.svg" alt="Task and Join"/>  |
| <img src="assets/transformer_user/implicitTask/pTaskAndJoinSplit.svg" alt="Task and JoinSplit"/> | <img src="assets/transformer_user/implicitTask/bTaskAndJoinSplit.svg" alt="Task and JoinSplit"/>  |


TODO: Transition als split/join/beides (also in oder outdegree > 1) die einen Namen hat, muss als zwei bpmn elemente dargestellt werden
        bei Split ist neuer Task vor Gateway, bei Join nach Gateway und bei JoinSplit ist Task zwischen zwei gateways
    Place -> Transition(RandomName) -> Place
    Place ->

    -> ANDGateway -> Task(RandomName) -> 
    ->

If the Petrinet contains WoPeD-specific workflow operators, they will be handled with the following logic:

| Workflow Net | BPMN |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORS.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfANDSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDSJ.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfXORSJ.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORSJ.svg) |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pANDXOR.svg) | ![alt text](assets/transformer_user/petrinet_to_bpmn/bANDXOR.svg) |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pXORAND.svg) | ![alt text](assets/transformer_user/petrinet_to_bpmn/bXORAND.svg) |
| <img src="assets/transformer_user/implicitTask/pTaskMessageAndJoin.svg" alt="TaskTimer and Split"/> | <img src="assets/transformer_user/implicitTask/bTaskMessageAndSplit.svg" alt="TaskMessage and Split"/>  |
| <img src="assets/transformer_user/implicitTask/pTaskTimerAndSplit.svg" alt="TaskTimer and Split"/> | <img src="assets/transformer_user/implicitTask/bTaskTimerAndSplit.svg" alt="TaskTimer and Split"/>  |

TODO: implizieter Task bei allen Workflowoperatoren funktioniert wie bei normaler Transition. Hier können nicht nur AND sondern auch XOR-Operator implizieter Task haben

TODO: Transition ohne Namen mit Message oder Time wird zu intermediateCatchEvent ohne namen transformiert
      Transition mit Namen wird als intermediateCatchEvent und Task gesplitet.
      Transition als gate/wf operator wird immer zu intermediateCatchEvent und entsprechendem BPMN-Gateway gesplittet

TODO: Elemente mit Resource werden zur swimlane mit resource-name hinzugefügt
      Pool bekommt namen von organizationName
      Alle neuen BPMN Elemente ohne mögliche Zuordnung landen in "Unkown participant" Lane
      Wenn Subprocess mindestens eine resource (aber dann alle anderen resourcen in selbem subprocess den selben namen haben sonst Exception) wird auch subprocess auf root ebene zu Lane hinzugefügt
