## Validation
Validating means comparing the settings (that is, the list of available stereotypes, relationships, OCL constraints, cardinalities, and attribute types) to either different settings, or a particular diagram. In this case, you can compare an XMI input to the current settings or the current diagram, or compare the current diagram with the current settings. This functionality is available to you through the Tools->Validation menu. The results of a comparison can be seen at the bottom of the dialogue.

## Evalutation
Using the evaluation tool, the user can reveal failed constraint checks. Upon activating the tool, a bottom section appears with several parts:
* A table shows the constraints that failed to pass. Clicking on the number of the relationship (under the # column) moves the viewpoint to the relationship in question.
* The “Reevaluate” button rechecks whether the constraints pass.
* The “Close” button closes the section.

Furthermore, relationships that fail the check turn red, and relationships that were selected via the evaluation table turn yellow.