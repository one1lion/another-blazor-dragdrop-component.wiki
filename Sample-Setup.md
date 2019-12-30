# Development Process for Sample Setup:

- Started with creating a new Blazor Server project
- Branched to separate the process of making a sample that shows the functionality for the component
- Needed to recreate the project since I somehow managed to choose gRPC instead of Blazor Server
- Sketched out the basic HTML for a set of lists that should allow dragging and dropping within and between them
- Found that (at minimum) Firefox needs to use `event.dataTransfer.setData(...)` on the `ondragstart` event in order to work, so followed an example of listening for DOMTree changes to add event listeners to all elements with matching `*[draggable=true]`
- Created a `DraggableItem<T>` object that wraps the objects to be used for the lists and used the component event `OnInitialized` to pre-populate it with the data used for the `<LI>`s
- Replaced the static HTML structure with a `foreach` loop through all of the `DraggableItem<T>`s
- Added the `HandleDragStart`, `HandleDragEnd`, and `HandleDrop` functions to the code block that will be used as the handlers for dragging and dropping items
- Used the same approach as [Chris Sainty](https://chrissainty.com/investigating-drag-and-drop-with-blazor/) for grabbing a reference to the item being dragged into a local variable
- Added parameters to the Start event for which item is being dragged
- Filled in the logic for Start (set curItem to the passed in item, as well as set dragging to true) and End (set dragging to false), and Drop handlers 
- Added parameters to the Drop event for which groupName the item is being dropped into and at what ordered index it is being dropped in
- Wrote `MoveItem` the function for moving a draggable item and renumbering each affected group's item order to remove gaps and handle duplicate orders - NOTE: by default, we are assuming that groups are alphabetized for now.  We might have a group order later that allows us to specify what order to display the groups (and potentially make the groups drag and drop as well
- Added a "drop after" element and rigged up the logic for the list items to update while dragging
- Setup the home page to describe the functionality of what I am dubbing Live Reorder
- While doing this, decided to have two versions of the drag and drop sample, one that uses DIVs and one that uses Unordered Lists
- Finished up the simple Sample Drag and Drop page and merged to master to prepare for the next step, which is turning it into a reusable component