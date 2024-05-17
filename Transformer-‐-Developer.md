This section is intended for developers who want to contribute and understand the basic structure and design of the transformer. If you haven't already, check the User section first to understand the supported elements and transformation rules. To set up a new repository and the local development environment, see the other sections in this wiki.

The discussed topics include the BPMN and Petri net models, the test concept, and the actual transformation with pre- and post-processing steps.

# Models

To simplify the parsing and construction of the XML-based diagrams, the **pydantic_xml** XML Objectmapper package is used. All models are defined [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/tree/main/src/transform/transformer/models). Particularly important are the BPMN [Process](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/models/bpmn/bpmn.py#L87) and PNML [Net](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/models/pnml/pnml.py#L53) classes. These classes define most of the mapped tags, as well as numerous helper structures and methods. They are used to modify the diagrams more efficiently with dictionary lookups because the object mapper only allows sets or lists.

# Transformation

For the BPMN to Petri net transformation, the most important function can be found [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/transform.py#L33), and for the Petri net to BPMN transformation [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_petrinet_to_bpmn/transform.py#L44).

The transformation can be simplified into the following steps:
1. Apply preprocessing to the source diagram.
2. Move workflow-related elements from the source diagram to temporary storage.
3. Use the mapping rules to add the remaining elements to the target diagram.
4. Use the mapping rules to add the previously moved workflow elements to the target diagram.
5. Add the edges to the target diagram.
6. If necessary, apply postprocessing to the target diagram.

Although these steps may seem overcomplicated at first—since preprocessing could be handled directly while creating the target diagram without modifying the source diagram—this approach improves readability and maintainability. Therefore, a potentially less efficient but more understandable approach was chosen.

## Preprocessing

### BPMN to Petri Net

To handle OR-gates, they are [replaced with a combination of XOR and AND operators](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/preprocess_bpmn/extend_process.py). This requires finding the last flow that joins each opened flow from the OR-split. Since this cannot be done reliably with very complex diagrams, it is a heuristic that tries its best but might fail.

To handle subprocesses with the ST-net as a target, all subprocesses are recursively [expanded](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/preprocess_bpmn/extend_process.py). This means that all the child elements of a subprocess are placed into the parent.

### BPMN to Workflow Net

Here, the OR-gateway extension is conducted as described above. 

Additionally, unnecessary gateways that do not split the control flow are [removed](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/preprocess_bpmn/extend_process.py#L7), and a temporary **GenericBPMNNode** is [placed](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/preprocess_bpmn/extend_process.py#L26) between adjacent gateways.

Finally, another **GenericBPMNNode** is [placed](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_bpmn_to_petrinet/preprocess_bpmn/insert_adjacent_subprocesses.py) between adjacent subprocesses. 

These **GenericBPMNNodes** will be transformed to the necessary places to succeed in the transformation.

### Petri Net to BPMN

Due to the well-defined rules compared to BPMN, less preprocessing is necessary. Currently, the only preprocessing is [splitting combined workflow operators](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_petrinet_to_bpmn/preprocess_pnml/split_different_operator.py). This includes only the mixed operators that are replaced with two single operators.

## Postprocessing

### Petri Net to BPMN

Because Petri nets cannot have a place following another place or a transition following another transition, elements like silent transitions must be introduced. Although these elements are removed during the transformation as part of the user guide, after applying the actual mapping rules, they are transformed into gates/empty tasks. Therefore, as part of the [postprocessing](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/transformer/transform_petrinet_to_bpmn/transform.py#L105-106), empty tasks and XOR-gates with exactly one incoming and outgoing flow are removed.

# Test Concept

The most important tests are located [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/blob/main/src/transform/tests/test.py). These tests isolate all mapping rules to facilitate easier debugging when specific elements are wrongly transformed.

The actual test cases are defined [here](https://github.com/Niyada/bpmn-pnml-transformer-poc/tree/main/src/transform/tests/testgeneration/testcases).

For each element or similar element groups like gateways, there is a function that creates the source and expected diagram as Diagram as Code.

```python
def start_end():
    case = "start_end"
    se_id = "start"
    ee_id = "end"
    bpmn = create_bpmn(case, [[StartEvent(id=se_id), EndEvent(id=ee_id)]])
    net = create_petri_net(
        case,
        [
            [
                Place(id=se_id),
                Transition(id=create_silent_node_name(se_id, ee_id)),
                Place(id=ee_id),
            ]
        ],
    )
    return bpmn, net, case 
```

The above example shows one of the simplest cases to check if the BPMN with only a start and end event is transformed properly. The Petri net that is generated in the test cases will then be compared to the defined **net**.

To test diagrams for equality, the methods in this [folder](https://github.com/Niyada/bpmn-pnml-transformer-poc/tree/main/src/transform/transformer/equality) are used. Because string equality has potential limitations for comparing XML-based diagrams, each element is transformed into a string with only specific attributes to compare the diagrams for equality.