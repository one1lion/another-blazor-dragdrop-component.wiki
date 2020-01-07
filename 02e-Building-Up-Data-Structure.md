I broke this into another section since I was pretty happy with the basic parts of the data structure that will represent the components (or at least can be used in conjunction with the Razor Components.)  I am adding functionality to the Interfaces (if they should be provided for free when implementing), or in the implementations that I plan on including as part of this.  I'll include that information below, but the short of it is that I have begun adding the methods for managing the items in the lists, such as adding, moving, copying, and grouping.

I will admit that my approach might be a bit on the complex or possibly overkill, but I thing it is fairly easy to follow.  I am also open to any suggestions, I think.  I don't really know how I will respond to them because I haven't received any and don't know how much time I will have to be able to modify my course.  We will find out if I get the opportunity to receive community feedback.  For now, I am continuing forward.  

Let's see how the current structure compares to the [most recent one](https://github.com/one1lion/another-blazor-dragdrop-component/wiki/02d-New-Approach-Second-Iteration).  I will list the interfaces and properties/methods in list format, but without the descriptions unless it has changed or is new, or if I have anything to add.

### The interfaces
- Interface `IDragAndDropElement`
  - Property - `string Id { get; }`
  - Property - `string Name { get; set; }`
  - Property - `IDragAndDropContainer Parent { get; set; }`
  - Property - `List<IDragAndDropElement> Siblings => ...`: reminder that this has predefined logic for identifying other `IDragAndDropElement`s that share this element's parent
- Interface `IDragAndDropContainer : IDragAndDropElement`
  - Property - `IList<IDragAndDropElement> Children { get; set; }`
  - 
- Interface `IDraggableElement : IDragAndDropElement`
  - Property - `DragEnabled { get; set; }`
  - Property - `List<string> AllowedTargetNames { get; set; }`
  - Method - `public bool CanDrop(IDragAndDropContainer container) => ...`: reminder that this has predefined logic for determining whether `this` can be dropped into a specified `IDragAndDropContainer`

I added a couple of interfaces, but have not fully fleshed them out.  They are in their early stages of thought, but I did not want to forget about them.  They are intended to represent different, more specific categories of elements within the DragAndDrop universe.

- Interface `IDragAndDropSeparator : IDragAndDropElement`: A specification for a making an IDragAndDropElement into a separator element.  I am thinking of implementations like a drop target (Drop Before, Drop After), or simply an element to place between Children in a container.  This might not be needed, though.
- Interface `IDragAndDropGroupable : IDragAndDropElement`: A specification for a making an IDragAndDropElement group-able.  Currently, I have the logic for grouping two `IDragAndDropElement`s in the interface for `IDragAndDropElement`.  I am thinking of moving it into this interface to allow for finer granularity for the implementations; however, I am not sure that is needed, either.  Since the `GroupWith` method is pre-defined in the `IDragAndDropElement`, if a developer wanted to implement anything that draws its specification from `IDragAndDropElement`, they could simply ignore or even override that method.  For example, they could override it with `...GroupWith... => throw new InvalidOperationException();`

### The implementations
- Class `DragAndDropContainer : IDragAndDropContainer`
- Class `DraggableItem<T> : IDraggableElement`
  - Property `public T Item { get; set; }`
- Class `DraggableGroup : IDraggableElement, IDragAndDropContainer`: I am still thinking that I want this to be an extension of `DragAndDropContainer` that also implements `IDraggableElement`