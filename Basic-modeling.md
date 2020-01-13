## Getting started
ontoGrapher is a diagram modeling component intended to communicate with various Semantic Web technologies. Its basic components are:
* Stereotypes - resources that have certain types and properties,
* Relationships - connections between stereotypes,
* Packages - collections of instances of stereotypes,
* Modules - imported stereotypes,
* Diagrams - visualizations of selected instances and relationships.

For more details on how to locate these components in ontoGrapher, see [Component layout](Component-layout). **For the purposes of disambiguation, uninstantiated stereotypes will be referred to as Stereotypes, whereas instances of stereotypes will be called Instances.**

Stereotypes , relationships, and Modules are provided to you via component configuration. For more information, check out the Technical Details articles on the wiki.

A project is composed of packages and diagrams. Packages reflect the instances of stereotypes, whereas Diagrams visualize the arrangements of these instances and the connections between them. To name the project, select "Project name..." from the File submenu in the Menu panel.
## Creating instances
Instances are created by dragging the desired stereotype from the Stereotypes tab of the element panel (⬜, first tab) onto the canvas. Upon doing so, the instance is displayed on the canvas and is created in the root package (more on this later). This instance can be moved by dragging the instance around, can be edited by clicking on it using the detail panel (as described in [Modifying elements](Modifying-elements)). You can hide the instance by highlighting it and pressing the Delete key.

**Note: Hiding the instance does not delete it from the project! The instance can be deleted only via [Package management](Package-management).**

## Using relationships
Once you have two or more instances on the canvas, you can connect them via relationship available to you in the second tab of the element panel (➡, second tab). From the on, connection of instances is done via dragging from one port (a bright green box visible upon mousing over an edge of the instance) to another. Clicking on the relationship while holding Shift selects it and brings up the detail panel for that relationship. Pressing Delete on that selected relationship deletes it. **This is in contrast with pressing delete on an instance, which only hides that instance.** Otherwise, dragging the relationship line around bends the line. Right clicking on a relationship brings up a context menu, allowing you to modify the relationship in various ways (for example, adding/changing cardinalities).
## Using the canvas
Shift + dragging in the canvas creates a selection box, allowing you to select multiple elements at the same time. Dragging and scrolling moves and zooms the canvas, respectively.
## Using packages
Packages are collections that allow you to organize your instances. Initially, all instances are created in the root(🔰) package, but you can move them around into other packages. You can see packages in the third tab on the Element panel (📦). They are designated by the ✏ icon in the list, as they are the elements in the list that can be modified. For more information, see [Package management](Package-management).
## Using modules
Modules are collections of instances that are imported from vocabularies, but are not instances present in the project. These cannot be modified. You can use them in your project by selecting a module from the list in the 📦 tab (they are designated by 📄) and dragging it onto the canvas.
## Using diagrams
Diagrams are individual visualizations of instances and the relationships between them. Switching diagrams therefore changes the elements on the canvas. For more information, see [Diagram management](Diagram-management).
## Saving and loading
After you are finished working on your project, you can save it via File->Save project... on the menu panel. This produces a JSON containing the details of your project. If you decide to work on your project afterwards, insert this JSON into the input box in File->Load project...