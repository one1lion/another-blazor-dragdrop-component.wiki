# Development Process for Separating into Components:
- Branched main into new working branch
- Created a Component Library (modified .NET Standard Class Library)
- Moved the `DraggableItems` class to the Components project
- Removed the `draganddrop-compat.js` file (while testing to make sure I didn't lose any functionality, found that the `draganddrop-compat.js` file was no longer needed to make the drag and drop functionality work in Firefox and IE, although I am not sure why)
- Created an Item component (in the `DraggableItems.Components` library) for both the DIV and the LI versions
- (Starting with the LI version) Created the parameter for the `DraggableItem<TItem>` that will be used to populate this component
- Since this is using a generic type, declared a `typeparam TItem` for this component
- Copy and pasted the code from the sample for one LI
- Modified it to use the component's parameters
- Created a `RenderFragment<TItem>` parameter to be used as the Item Template for displaying the item
- Created the signatures for the event handlers.  The might need to be adjusted as I am looking at the [sample from Chris Sainty](https://chrissainty.com/investigating-drag-and-drop-with-blazor/) and am liking the concept of having the container be a cascading parameter
- Did the same for the DIV version
- Since it looks like the different types are going to be similar enough, created a Base component class with a generic type defined: `DragAndDropItemBase<TItem>`
- Changed the components to inherit from this base class
- This should make it easy to implement custom `DragAndDropItem<TItem>` components once I figure out how to require an element that is draggable
- Started making the two Group components
- Decided the Group component could be one with a "Style" switch to determine whether to use UL or DIV
- Made a `public enum DragAndDropStyle` to switch between list and div type
- Started working on the `DragAndDropContainer<TItem>` component
- Used the Chris Sainty's approach for passing the Container as a cascading parameter and considered alternatives to using an generic RenderFragment
  - Thoughts: I want this to be 1 or more DragAndDropGroups.  I also want to allow the TItem to be any type.  My first thought and run-through required a `GroupPropertyName` and used reflection to set the wrapping `DraggableItem`'s  `GroupName` property.  I would prefer that the TItem could be anything that does not need a GroupName.  That would defeat the purpose of the DraggableItem wrapper.  However, if the developer does have an object that has a property they want to use as the GroupName, I want to allow them to specify it and the groups to be auto-generated based on that.  I'll start with that in mind since it is mostly done.
  - More Thoughts: I believe I am spinning in circles trying to determine how to best accomplish the flexibility I am trying to achieve.  Let's look at this again.  The features I want are (from the mindset of the developer using the component):
    - Multiple drag and drop groups that can have items dragged between and/or within them
    - Specify which items can be dragged and dropped into which groups
    - Nest groups as a DragAndDropItem within another group
    - Customize the way an item appears
    - Customize the way the content between items appears (such as allowing for content to be placed after the "drag after" element)
    - For each group, specify whether it should use UL or DIV elements
    - For the container, specify what the default style should be for each group (UL or DIV)
    - Turn on/off a flag for Live Updating (updating the list order while dragging)
    - Customize the CSS styling for the elements, to include event driven styling (ItemDraggingCssClass, NoDropCssClass, DropAllowedCssClass, DropBeforeMarkerCss, DropAfterMarkerCss, GhostItemOnDragCss, etc)
    - Have a default style that are easily overridden (for times when the default style is acceptable to developer with small tweaks, like color, font-family, font-size)
  - Looking through this list, although it is incomplete, I can trim out some of the features that are making this more challenging to be able to implement it in pieces.  In the project I want to use this for, I have a version of this that is not very customizable and does not implement the needed features.  Remember that the goal for that component is to be used to group together search parameters where a parameter is made up of a field, operator, and criteria.  It is easy to make that into an item, but relating that item with the next item (with an "And" or an "Or") and grouping items together to relate to the next are the challenging parts.  For now, I'm going to take a break.

    
    