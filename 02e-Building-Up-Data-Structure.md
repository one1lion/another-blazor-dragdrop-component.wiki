I broke this into another section since I was pretty happy with the basic parts of the data structure that will represent the components (or at least can be used in conjunction with the Razor Components.)  I am adding functionality to the Interfaces (if they should be provided for free when implementing), or in the implementations that I plan on including as part of this.  I'll include that information below, but the short of it is that I have begun adding the methods for managing the items in the lists, such as adding, moving, copying, and grouping.

I will admit that my approach might be a bit on the complex or possibly overkill, but I thing it is fairly easy to follow.  I am also open to any suggestions, I think.  I don't really know how I will respond to them because I haven't received any and don't know how much time I will have to be able to modify my course.  We will find out if I get the opportunity to receive community feedback.  For now, I am continuing forward.  

Let's see how the current structure compares to the [most recent one](https://github.com/one1lion/another-blazor-dragdrop-component/wiki/02d-New-Approach-Second-Iteration).  I will list the interfaces and properties/methods in list format, but without the descriptions unless it has changed or is new, or if I have anything to add.

### The interfaces
- *Interface* - **`IDragAndDropElement`**
  - *Property* - **`string Id { get; }`**
  - *Property* - **`string Name { get; set; }`**
  - *Property* - **`IDragAndDropContainer Parent { get; set; }`**
  - *Property* - **`public List<IDragAndDropElement> Siblings => ...`**: reminder that this has predefined logic for identifying other `IDragAndDropElement`s that share this element's parent
  - *Method* - **`public TDragAndDropContainer GroupWith<TDragAndDropContainer>(IDragAndDropElement element, bool showFirst = false) where TDragAndDropContainer : IDragAndDropContainer { /* I'll spell this one out below */ }`**: This one is a mouthful, but let's see what we have.  I decided to provide a predefined method for grouping any two objects that implement `IDragAndDropElement` into a new object that implements `IDragAndDropContainer` that has the two `IDragAndDropElement`s as its children.  The method should also return the new container.  That's the basics of it.  The longer version will be provided in the comments of the code (shown below).  Feel free to read about it below.
  ```csharp
    /// <summary>
    /// Groups this element with the specified <see cref="DragAndDrop.Components.Interfaces.IDragAndDropElement"/>
    /// into a new <see cref="DragAndDrop.Components.Interfaces.IDragAndDropContainer"/>
    /// </summary>
    /// <typeparam name="TDragAndDropContainer">
    /// The implemented type if <see cref="DragAndDrop.Components.Interfaces.IDragAndDropContainer"/>
    /// </typeparam>
    /// <param name="element">
    /// The <see cref="DragAndDrop.Components.Interfaces.IDragAndDropElement"/> to group with
    /// </param>
    /// <param name="showFirst">Whether or not this item should appear first in the new group</param>
    /// <returns>The new <see cref="DragAndDrop.Components.Interfaces.IDragAndDropContainer"/></returns>
    public TDragAndDropContainer GroupWith<TDragAndDropContainer>(IDragAndDropElement element, bool showFirst = false) where TDragAndDropContainer : IDragAndDropContainer {
      // Hold the parent reference of the element being grouped with (if the element has a parent)
      var containerParent = element.Parent;
      // Construct the Name for the new container
      var newContName = $"({(showFirst ? $"{Name}_{element.Name} Group" : $"{element.Name}_{Name} Group")})";
      // Hold the current index of this element
      var myIndex = Parent is null ? 0 : Parent.Children.IndexOf(this);
      // Hold the current index of the element being grouped with
      var targetIndex = (containerParent is null ? 0 : containerParent.Children.IndexOf(element));
      // Subtract 1 from the target index if this element's parent is the same as the element being grouped with's parent
      //   and this element's index is lower than the element being grouped with's index
      targetIndex -= (Parent is { } && Parent == containerParent && myIndex < targetIndex ? 1 : 0);

      // Make a new container for the elements
      var newContainer = (TDragAndDropContainer)Activator.CreateInstance(typeof(TDragAndDropContainer));

      // Set the name value to name constructed above
      newContainer.Name = newContName;

      // Determine if the newContainer has a property named "AllowedTargetNames"
      PropertyInfo newGroupAllowedTargetsProp = typeof(TDragAndDropContainer).GetProperty("AllowedTargetNames");

      // Prepare to accumulate allowed drop target names
      var newContAllowedTargetNames = new List<string>();

      // Determine if this element has a property named "AllowedTargetNames"
      Type myType = GetType();
      PropertyInfo myAllowedTargetsProp = myType.GetProperty("AllowedTargetNames");
      // If this element has an AllowedTargetNames property, add the new group name to it if it doesn't already contain it
      if (myAllowedTargetsProp is { }) {
        var curTargets = (List<string>)myAllowedTargetsProp.GetValue(this);
        // Accumulate the current allowed target names
        newContAllowedTargetNames.AddRange(curTargets);
        if (!curTargets.Contains(newContName)) { curTargets.Add(newContName); }
      }

      // Determine if the element being grouped with has a property named "AllowedTargetNames"
      Type elemType = element.GetType();
      PropertyInfo elemAllowedTargetsProp = elemType.GetProperty("AllowedTargetNames");
      // If the target element has an AllowedTargetNames property, add the new group name to it if it doesn't already contain it
      if (elemAllowedTargetsProp is { }) {
        var curTargets = (List<string>)elemAllowedTargetsProp.GetValue(this);
        // Accumulate the current allowed target names
        newContAllowedTargetNames.AddRange(curTargets);
        if (!curTargets.Contains(newContName)) { curTargets.Add(newContName); }
      }

      // If the new group has the AllowedTargetNames property (in other words, it is Draggable), initilize the property
      // to a new List<string>
      if (newGroupAllowedTargetsProp is { }) {
        newGroupAllowedTargetsProp.SetValue(newContainer, newContAllowedTargetNames.Distinct().ToList());
      }

      // Add the elements in order based on the "showFirst" flag
      newContainer.AddChild(element);
      newContainer.AddChild(this, showFirst ? 0 : 1);

      // If the element that this element is being grouped with had a parent,
      //   add the new container to that parent's children at the original element's index
      if (containerParent is { }) { 
        containerParent.AddChild(newContainer, targetIndex);
        // Also, add the container parent's name as an allowed target name if the new group has the AllowedTargetNames property
        if (newGroupAllowedTargetsProp is { }) {
          var curTargets = (List<string>)newGroupAllowedTargetsProp.GetValue(this);
          if (!curTargets.Contains(containerParent.Name)) { curTargets.Add(containerParent.Name); }
        }
      }

      // Return the newly created IDragAndDropContainer
      return newContainer;
    }
  ```
  - *Method* - **`public IDragAndDropContainer GroupWith(IDragAndDropElement element, bool makeDraggable, bool showFirst = false)`**: The body of this method is below.  This method is a convenience method for returning either a `DragAndDropContainer` or a `DraggableGroup` whose children contains this `DraggableItem<T>` and the specified `IDragAndDropElement element`.  It might be easier then typing `var newContainer = (DraggableGroup)((IDragAndDropElement)elementToBeGrouped).GroupWith<DraggableGroup>(otherElement, showFirst);`, but it can only return one of the implementations of `IDragAndDropContainer` that are predefined in this project, which are currently `DragAndDropContainer` or `DraggableGroup`.
  ```csharp
    /// <summary>
    /// A convenience method for returning either a 
    /// <see cref="DragAndDrop.Components.DragAndDropContainer" /> or a
    /// <see cref="DragAndDrop.Components.DraggableGroup" />
    /// </summary>
    /// <param name="element">
    /// The <see cref="DragAndDrop.Components.Interfaces.IDraggableElement"/>
    /// to group this element with
    /// </param>
    /// <param name="makeDraggable">
    /// If true, this will return a <see cref="DragAndDrop.Components.DraggableGroup" />, otherwise it will return
    /// a <see cref="DragAndDrop.Components.DragAndDropContainer" />
    /// </param>
    /// <param name="showFirst">Whether or not this item should appear first in the new group</param>
    /// <returns>
    /// If <paramref name="makeDraggable"/> is true, a <see cref="DragAndDrop.Components.DraggableGroup" />, 
    /// otherwise a <see cref="DragAndDrop.Components.DragAndDropContainer" />
    /// </returns>
    public IDragAndDropContainer GroupWith(IDragAndDropElement element, bool makeDraggable, bool showFirst = false) =>
      makeDraggable ?
        GroupWith<DraggableGroup>(element, showFirst) :
        GroupWith<DragAndDropContainer>(element, showFirst);
  ```

  - *Method* - **`IDragAndDropElement Clone()`**: Creates a deep copy of this element.  This is currently not implemented anywhere, but I plan on providing predefined code for this in the `IDraggableElement` interface.  I imagine it to be similar to the `GroupWith` methods above.  I will need to take into consideration that the element to be cloned will have reference types as some of the properties, and, given that I have made the decision that it will be a deep copy, I will need to figure out how to create copies of objects for the properties that are references.  
  I was thinking of using `Object.MemberwiseClone`, but since an interface is not a concrete class, this would fail.  I might be able to do that in the override for Clone in `DraggableItem<T>` for creating a copy of `T Item`, though.  Otherwise, I think I will only try to use reflection to see if the current instance that is running this method has a Parent, Children, or Item property...at least to begin with.  I might be able to come up with the logic to check all properties, copy all that are values (the way MemberwiseClone does, I think), run the Clone method on any of the properties that are from one of the implementations known by this universe, and for remaining properties that are references, try to perform the MemberwiseClone for them.  That's a lot to think about.

- *Interface* - **`IDragAndDropContainer : IDragAndDropElement`**
  - *Property* - **`IList<IDragAndDropElement> Children { get; set; }`**
  - *Method* - **`public void AddChild(IDragAndDropElement element, int? targetIndex = default) { ... }`**: A predefined method for adding an element that does not already exist as a child of this `IDragAndDropContainer`.
  - *Method* - **`public void AppendChild(IDragAndDropElement element) { AddChild(element); }`**: A predefined convenience method that performs the same operation as `AddChild(element);`.  That is, it appends an element that does not already exist as a child of this `IDragAndDropContainer`.
  - *Method* - **`public void PrependChild(IDragAndDropElement element) { AddChild(element, 0); }`**: A predefined convenience method that performs the same operation as `AddChild(element, 0);`.  That is, it prepends an element that does not already exist as a child of this `IDragAndDropContainer`.
  - *Method* - **`public void MoveChild(IDragAndDropElement existingChild, int? targetIndex = default) { ... }`**: A predefined method for moving an existing element within the list of children to a target index.
  - *Method* - **`public void MoveChild(int index, int? targetIndex = default) { ... }`**: A predefined method for moving an existing child at a specified index to a target index.
  - *Method* - **`public IDragAndDropElement RemoveChild(IDragAndDropElement element) { ... }`**: A predefined method for removing an existing child of this `IDragAndDropContainer`.  It returns the removed child element.
  - *Method* - **`public IDragAndDropElement RemoveChild(int index) { ... }`**: A predefined method for removing an existing child of this `IDragAndDropContainer` by its index.  It returns the removed child element.
  - *Method* - **`public IDragAndDropElement CopyChild(IDragAndDropElement existingChild, IDragAndDropContainer toContainer, int? targetIndex = default) { ... }`**: A predefined method for copying an existing child of this `IDragAndDropContainer`.  The target `IDragAndDropContainer` can be the same or different. If the target index is default, then the copied element will be added to the end.
  - *Method* - **`public IDragAndDropElement CopyChild(int index, IDragAndDropContainer toContainer, int? targetIndex = default) { ... }`**: A predefined method for copying an existing child of this `IDragAndDropContainer` by its index.  The target `IDragAndDropContainer` can be the same or different. If the target index is default, then the copied element will be added to the end. 
- *Interface* - **`IDraggableElement : IDragAndDropElement`**
  - *Property* - **`DragEnabled { get; set; }`**
  - *Property* - **`List<string> AllowedTargetNames { get; set; }`**
  - *Method* - **`public bool CanDrop(IDragAndDropContainer container) => ...`**: reminder that this has predefined logic for determining whether `this` can be dropped into a specified `IDragAndDropContainer`
  - *Method* - **`public bool AddTo(IDragAndDropContainer targetContainer, int? targetIndex = default) { ... }`**: A predefined method for adding this element to the specified container at the specified index
  - *Method* - **`public bool CopyTo(IDragAndDropContainer targetContainer, int? targetIndex = default) { ... }`**: A predefined method for copying this element to the specified container at the specified index
  - *Method* - **`public IDraggableElement RemoveFrom(IDragAndDropContainer targetContainer) { ... }`**: A predefined method for removing this element from the specified container
  - *Method* - **`public bool Move(IDragAndDropContainer targetContainer, int? targetIndex = default) { ... }`**: A predefined method for moving this element to a specified container at the specified index

I added a couple of interfaces, but have not fully fleshed them out.  They are in their early stages of thought, but I did not want to forget about them.  They are intended to represent different, more specific categories of elements within the DragAndDrop universe.

- *Interface* - **`IDragAndDropSeparator : IDragAndDropElement`**: A specification for a making an `IDragAndDropElement` into a separator element.  I am thinking of implementations like a drop target (Drop Before, Drop After), or simply an element to place between Children in a container.  This might not be needed, though.
- *Interface* - **`IDragAndDropGroupable : IDragAndDropElement`**: A specification for a making an `IDragAndDropElement` group-able.  Currently, I have the logic for grouping two `IDragAndDropElement`s in the interface for `IDragAndDropElement`.  I am thinking of moving it into this interface to allow for finer granularity for the implementations; however, I am not sure that is needed, either.  Since the `GroupWith` method is pre-defined in the `IDragAndDropElement`, if a developer wanted to implement anything that draws its specification from `IDragAndDropElement`, they could simply ignore or even override that method.  For example, they could override it with `...GroupWith... => throw new InvalidOperationException();`

### The implementations
- *Class* - **`DragAndDropContainer : IDragAndDropContainer`**
- *Class* - **`DragAndDropItem<T> : IDragAndDropElement`**: A new class that is an implementation of `IDragAndDropElement` that wraps content.  It is the basic implementation of the smallest (? ...topmost, maybe? ...possibly innermost?) element that can be used in the drag and drop universe which also wraps content of any type.  This is where the additional property (the item wrapped by this element) is now defined
  - *Property* - **`public T Item { get; set; }`**
- *Class* - **`DraggableItem<T> : DragAndDropItem<T>, IDraggableElement`**: This is now defined as a `DragAndDropItem` that also implements `IDraggableElement`. Aside from the two implemented properties, 
- *Class* - **`DraggableGroup : DragAndDropContainer, IDraggableElement`**: I changed this back to be an extension of `DragAndDropContainer` that also implements `IDraggableElement` so that it could inherit everything that a `DragAndDropContainer` already has implemented.

I will need to go through this and fill in the AddChild, RemoveChild, etc...  After this the next page will most likely be to do with the `Clone` method.  After that, verifying that the data structure works (which I started doing in the `TestDataStructure.razor` and `DragAndDropSampleUsingDataStructure.razor` files in the Blazor project).