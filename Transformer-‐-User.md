The following documentation outlines the basic transformation behavior and constraints. It details the supported elements and transformation rules.
# Swagger documentation and Bruno Collection

You can find the Swagger documentation [here](https://niyada.github.io/bpmn-pnml-transformer-poc/). Please take note that Swagger only works if the XML does not contain any line breaks and all quotation marks are escaped with a backslash as shown in the examples. Furthermore, the error cases are not correctly displayed in Swagger. For a better experience please use the Bruno Collection which you can find [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/tree/main/docs/Bruno-Collection/BPMN-PNML-Transformer).

# BPMN Transformation

The sections below explain which BPMN elements are transformed into which Petri/workflow net elements.

## BPMN Input Constraints

While Petri nets have a mathematical foundation, BPMN diagrams have fewer semantic constraints compared to Petri nets. As a result, not all BPMN constructs can be easily converted to Petri nets and some may require specific constraints. The input BPMN must adhere to the following constraints to ensure a successful transformation:

- BPMN Standard 2.0
- Syntactically correct XML, e.g., only supported tags or matching opening/closing tag names
- All OR-gates that are opened should be closed. Depending on the complexity and amount of gates used, this may not always be necessary, but in certain cases, the transformation could fail or be incorrect.
- Subprocesses must have exactly one start and end flow 
- Multiple input or output flows are only allowed for gateways
- Unsupported elements are not allowed

## To Workflow net 

### Supported elements

| BPMN | Petrinet |
| --- | --- |
| <img width="400"/> <img src="assets/transformer_user/bpmn_to_petrinet/bStart.svg" alt="BPMN Start Event"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pStart.svg" alt="Petrinet Start Event"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/bEnde.svg" alt="BPMN End Event"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pEnde.svg" alt="Petrinet End Event"/> |
| <img src="assets/transformer_user/bpmn_to_petrinet/BTask.svg" alt="BPMN Task"/> | <img src="assets/transformer_user/bpmn_to_petrinet/pTask.svg" alt="Petrinet Task"/>  |
| ![BPMN Process](assets/transformer_user/bpmn_to_petrinet/bProcess.svg) | ![Workflow Subprocess](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) |
| <img src="assets/transformer_user/bpmn_to_petrinet/bORJ.svg" alt="BPMN OR join/split"/> | There are no equivalent mappings for OR Gates. OR Gates will be replaced with a combination of AND and XOR Gates before the actual transformation, and these new elements will be transformed with the rules described above. Beware that the replacement uses a heuristic which could fail for overly complex diagrams. See an example under this table. |
| ![BPMN AND Join](assets/transformer_user/bpmn_to_petrinet/bANDJ.svg) | ![Workflow AND Join](assets/transformer_user/bpmn_to_petrinet/wfANDJ.svg) |
| ![BPMN AND Split](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) | ![Workflow AND Split](assets/transformer_user/bpmn_to_petrinet/wfANDS.svg) |
| ![BPMN XOR Join](assets/transformer_user/bpmn_to_petrinet/bXORJ.svg) | ![Workflow XOR Join](assets/transformer_user/bpmn_to_petrinet/wfXORJ.svg) |
| ![BPMN XOR Split](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) | ![Workflow XOR Split](assets/transformer_user/bpmn_to_petrinet/wfXORS.svg) |
| ![BPMN AND-Split-Join](assets/transformer_user/bpmn_to_petrinet/bANDSJ.svg) | ![Workflow AND-Split-Join](assets/transformer_user/bpmn_to_petrinet/wfANDSJ.svg) |
| ![BPMN XOR-Split-Join](assets/transformer_user/bpmn_to_petrinet/bXORSJ.svg) | ![Workflow XOR-Split-Join](assets/transformer_user/bpmn_to_petrinet/wfXORSJ.svg) |
| <img src="assets/transformer_user/trigger/bMessageEvent.svg" alt="Message Event"/> | <img src="assets/transformer_user/trigger/pMessageEvent.svg" alt="Message Event"/> |
| <img src="assets/transformer_user/trigger/bTimerEvent.svg" alt="Timer Event"/> | <img src="assets/transformer_user/trigger/pTimerEvent.svg" alt="Timer Event"/> |
| <img src="assets/transformer_user/trigger/bTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/> <br/> Event and following task combination | <img src="assets/transformer_user/trigger/pTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/> |
| <img src="assets/transformer_user/trigger/bTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> <br/> Event and following task combination | <img src="assets/transformer_user/trigger/pTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> |
| <img src="assets/transformer_user/trigger/bSimpleLane.svg" alt="Swimlane"/> | <img src="assets/transformer_user/trigger/pSimpleResource.svg" alt="Trigger Resource"/> |


Example for Handling OR-Gateways

BPMN:

<img src="assets/transformer_user/bpmn_to_petrinet/OR_BPMN.svg" width="896" alt="OR Gateway BPMN"/>

Transformed Petri net:

<img src="assets/transformer_user/bpmn_to_petrinet/OR_Petrinet.svg" width="896" alt="OR Gateway Petrinet"/>



### Unmentioned Elements

The transformation rules shown above include only a subset of all possible BPMN elements. Many BPMN elements cannot be transformed because there are no equivalent elements in the Petri/workflow net standard. This includes elements that are part of the control flow, such as ExtensionElements or BusinessRuleTasks. If such an element is encountered the transformation will fail.

There are also elements like TextAnnotations that are not part of the control flow. While these elements cannot be transformed, they can be ignored without affecting the basic function of the BPMN diagram.

# Petrinet Transformation

## Petrinet Input Constraints

Compared to the BPMN to Petrinet transformation, nearly all Petrinet and Workflow extension elements can be easily converted to BPMN elements. Because of this, the rules and constraints are simpler.

- Syntactically correct
- Semantically correct
- Subprocesses must have at least one connected path from start to end

## Mapping to BPMN

| Petrinet | BPMN |
| --- | --- |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pStart.svg) <br/> Zero incoming arcs |  ![alt text](assets/transformer_user/bpmn_to_petrinet/bStart.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pEnde.svg) <br/> Zero outgoing arcs | ![alt text](assets/transformer_user/bpmn_to_petrinet/bEnde.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pTask.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/BTask.svg) |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pSimplePlace.svg) <br/> Exactly one incoming and outgoing arc | Will be removed if not part of a gateway. |
| ![alt text](assets/transformer_user/petrinet_to_bpmn/pSilentTransition.svg) <br/> Silent transition | Will be removed if not part of a gateway. |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pXORS.svg) <br/> More than one outgoing and/or incoming arc | ![alt text](assets/transformer_user/bpmn_to_petrinet/bXORS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/pANDS.svg) <br/> More than one outgoing and/or incoming arc | ![alt text](assets/transformer_user/bpmn_to_petrinet/bANDS.svg) |
| ![alt text](assets/transformer_user/bpmn_to_petrinet/wfSubprocess.svg) | ![alt text](assets/transformer_user/bpmn_to_petrinet/bProcess.svg) |
| <img src="assets/transformer_user/implicitTask/pTaskAndSplit.svg" alt="Task and Split"/> <br/> Split with implicit task (named gateway). | <img src="assets/transformer_user/implicitTask/bTaskAndSplit.svg" alt="Task and Split"/>  |
| <img src="assets/transformer_user/implicitTask/pTaskAndJoin.svg" alt="Task and Join"/> <br/> Join with implicit task (named gateway). | <img src="assets/transformer_user/implicitTask/bTaskAndJoin.svg" alt="Task and Join"/>  |
| <img src="assets/transformer_user/implicitTask/pTaskAndJoinSplit.svg" alt="Task and JoinSplit"/> <br/> Join/split with implicit task (named gateway). | <img src="assets/transformer_user/implicitTask/bTaskAndJoinSplit.svg" alt="Task and JoinSplit"/>  |

If the Petrinet contains WoPeD-specific workflow operators, they will be handled with the following logic:

| Workflow Net | BPMN |
| --- | --- |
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
| <img src="assets/transformer_user/trigger/pSimpleResource.svg" alt="Trigger Resource"/> | <img src="assets/transformer_user/trigger/bSimpleLane.svg" alt="Swimlane"/> |
| <img src="assets/transformer_user/trigger/pUnkownResource.svg" alt="Unkown Resource"/> <br/> Elements without roles in **Unkown Participant** lane. | <img src="assets/transformer_user/trigger/bUnkownLane.svg" alt="Unkown Lane"/> |
| <img src="assets/transformer_user/trigger/pMessageEvent.svg" alt="Message Event"/> | <img src="assets/transformer_user/trigger/bMessageEvent.svg" alt="Message Event"/> |
| <img src="assets/transformer_user/trigger/pTimerEvent.svg" alt="Timer Event"/> | <img src="assets/transformer_user/trigger/bTimerEvent.svg" alt="Timer Event"/> |
| <img src="assets/transformer_user/trigger/pTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/> <br/> Trigger transition as task. | <img src="assets/transformer_user/trigger/bTaskMessageEventCombination.svg" alt="TaskMessage Event Combination"/>|
| <img src="assets/transformer_user/trigger/pTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> <br/> Trigger transition as task. | <img src="assets/transformer_user/trigger/bTaskTimerEventCombination.svg" alt="TaskTimer Event Combination"/> |
| <img src="assets/transformer_user/trigger/pSimpleResource.svg" alt="Trigger Resource"/> | <img src="assets/transformer_user/trigger/bSimpleLane.svg" alt="Swimlane"/> |


| ID  | Ausnahme                                    | Beschreibung                                   | Exceptionparameter                                                      |
|-----|---------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------|
| 0   | UnexpectedError                             | Unerwarteter Fehler                            | ----                                                                    |
| 1   | NotSupportedBPMNElement                     | BPMN-Element wird nicht unterstützt            | Name von Element                                                        |
| 2   | MissingEnvironmentVariable                  | Fehlende Umgebungsvariable                     | Name von Variable                                                       |
| 3   | TokenCheckUnsuccessful                      | Token-Überprüfung nicht erfolgreich            | ----                                                                    |
| 4   | UnexpectedQueryParameter                    | Unerwarteter Abfrageparameter                  | Name von Query Parameter                                                |
| 5   | UnnamedLane                                 | Für jede Lane muss ein Name existieren         | ----                                                                    |
| 6   | UnknownIntermediateCatchEvent               | Unbekannten Intermediate-Event-Typ benutzt        | ----                                                                    |
| 7   | WrongSubprocessDegree                       | Subprozesse müssen genau 1 Ein- und Ausgang besitzen | ----                                                                    |
| 8   | ORGatewayDetectionIssue                     | Fehler bei der SPLIT-JOIN Erkennung eines OR-Gateways | ----                                                                    |
| 9   | SubprocessWrongInnerSourceSinkDegree        | Im Subprozess darf Quelle keinen eingehenden und Senke keinen ausgehenden Bogen besitzen  | ----                                                                |
| 10  | UnknownResourceOrganizationMapping          | Die Ressourcen müssen zur selben Organisation gehören | ----                                                                    |
| 11  | InvalidInputXML                             | Ungültiger Eingabe-XML-Inhalt                  | ----                                                                    |
| 12  | PrivateInternalException                    | Interne Fehler, die nicht für Benutzer sichtbar sein sollen  | ----                                        |
| 13  | InternalTransformationException             | Interne Fehler während der Transformation      | ----                                                                    |
| 14  | NoRequestTokensAvailable            | Aktuell keine Token für ein Transformations-Request verfügbar      | ----                                                                    |







