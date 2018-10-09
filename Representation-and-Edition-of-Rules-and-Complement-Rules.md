# Diagram representation and available tools
![](https://raw.githubusercontent.com/eMoflon/emoflon-ibex-sirius/master/docs/pictures/ruleViewAndTools.png)
## Meaning of graphic elements
* Rectangular elements are nodes, i.e. object variable patterns as named in the TGG meta-model. There are two types of nodes, source and target nodes
* Hexagon shaped elements are correspondences
* A green element represent an element with the ´++´ operator assigned to it, while black color means no operator assigned
* Elements with dashed border represents global elements, i.e. elements that are defined in other (parent) rules

## Creation tools
* **Source Node**:  Inserts a new source node at the desired position
*  **Target Node**: Inserts a new target node at the desired position
*  **Link**: Creates a new link between two nodes. With the first click you select the start node and with the second click the end node
*  **Correspondence**: Inserts a new correspondence at the desired position. By using this tool, a wizard window will be opened where you can select source, target and type of the new correspondence
*  **Attribute Condition**: Adds an attribute condition to the rule, e.g. eq_string, eq_boolean, concat, etc... By using this tool a dialog window will be opened where you can select the attribute condition to add. After that an embedded code editor will be opened where you can edit the attribute condition
*  **Create Local Reference for Global Element**: By using this tool on a global element, a local reference to it will be added to the rule, so you can override its definition.
Note: This tool is only available if the global view layer is enabled (default option).

## Edition tools
* **Open with Xtext Editor**: Opens the TGG-code of an element with a Xtext embedded editor, where you can directly modify it.
Note: This tool can only be used on local nodes and local correspondences.

## Navigation tools
* **Go to Definiton of Global Element**: Opens the diagram of the rule where the global element was defined in. If the global element were defined in more than one rule, then you will be asked to choose where to navigate to.
Note: This tool is only available if the global view layer is enabled (default option).

## Other tools and actions
* Tools in the Sirius toolbar
	* **Arrange All**: This is the first tool (left to right) in the Sirius toolbar. It triggers the auto-layout function to rearrenge all the elements in the diagram
	* **Open current TGG-Project**: Opens the diagram of the current TGG-Project
![](https://raw.githubusercontent.com/eMoflon/emoflon-ibex-sirius/master/docs/pictures/toolbar.png)
* Duoble-click on a local node or edge: Change the operator of the element, hence its color.
* Double-click on a global node: Triggers the "Go to Definiton of Global Element" tool on that global node.
* Reconnect link: You can reconnect the start and end nodes of a link edge. To do this, click on the link, then drag and drop the start or end of the edge (black dot) to its new start/end node.