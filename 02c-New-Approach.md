# Taking a New Approach

Well...not "new", since I am sure many other people have approached solving a components issue this way.  I just mean that I will be looking at solving this differently.  Instead of thinking how I can use Blazor Components to come up with a solution to implement the look and feel, I think it would be better if I worked with something more familiar, then applied it to Blazor.  I removed the need to think of it visually and can see that this is a data structures problem.  I need a data structure that can be a collection of either more of itself or of whatever type it takes.  For example, if you wanted, you could make an object that is a `List<List<List<string>>>`.  

I still think I want an overall Container object that is the starting point.  That object will get a List<TItem>, that is a List of items of whatever type the developer specifies.  It will have functions for turning that list into a `List<IDraggableElement<TItem>>`.  The `IDraggableElement<TItem>` will have two implementations: the `DraggableGroup<TItem>` and the `DraggableItem<TItem>`.  The `DraggableGroup<TItem>` will be a special type of `DragAndDropContainer<TItem>` that can be drag and dropped (where a `DragAndDropContainer<TItem>` cannot be drag and dropped).  The `DragAndDropContainer<TItem>` can have child `IDraggableElement<TItem>`s.

So, here is what I have:
- Two Interfaces
  - `IDragAndDropElement<T>` - The most basic type of element for the Drag And Drop functionality of which all other elements are derived.  It has:
    - `string Id`: A get only Id set to a new Guid when the object is created
    - `string Name`: A property that can be used as a name for that specific element, or for the name of the group which that element belongs
    - `IDragAndDropElement<T> Parent`: A nullable object representing the parent `IDragAndDropElement<T>`.  If this is null, then the element does not have a parent.
    - `IList<IDragAndDropElement<T>> Children`: A nullable list representing `IDragAndDropElement<T>`s that are to be nested within the containing `IDragAndDropElement<T>` element.  The children's parents will be the containing `IDragAndDropElement<T>` (i.e. `this`)
    - `public List<IDragAndDropElement<T>> Siblings => Parent?.Children?.Where(s => s.Id != Id).ToList()`: A predefined property that generates a list representing `IDragAndDropElement<T>`s that are to be nested within the containing `IDragAndDropElement<T>`'s parent element that have a different Id than `this.Id`.
  - `IDraggableElement<T> : IDragAndDropElement<T>` - An `IDragAndDropElement<T>` that is specified to be draggable.  It extends the specification for `IDragAndDropElement<T>` by adding the properties:
    - `int Order`: A numerical value indicating in which order should this item appear in the container it is in
    - `bool DragEnabled`: A flag to indicate whether or not this element should currently be allowed to be dragged
    - `List<string> AllowedTargetNames`: A list of target names (`IDragAndDropElement<T>.Name`s) the item can be dropped into/onto
    - and the method:
    - `bool CanDrop(string targetName) => targetName != null && AllowedTargetNames != null && AllowedTargetNames.Contains(targetName);`: A predefined method that indicates whether the current element can be dropped into or onto a specified target name
- Three Implementations
  - `DragAndDropContainerElement<T> : IDragAndDropElement<T>`:
  - `DraggableGroup<T> : DragAndDropContainerElement<T>, IDraggableElement<T>`: Extends the `DragAndDropContainerElement<T>` by implementing the `IDraggableElement<T>` interface
  - `DraggableItem<T> : IDraggableElement<T>`: An individual draggable item that cannot have children

---

Continued in [02d New Approach Second Iteration](02d-New-Approach-Second-Iteration)