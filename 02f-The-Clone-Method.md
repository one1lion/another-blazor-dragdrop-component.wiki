The process of creating a data structure to model the drag and drop functionality has been pretty fun so far.  It freed me up from having to think about what it would need to look like on the screen while implementing it.  Instead, I focused on how to manage the objects and what types of things each should be able to do.  That is, until I started thinking about the functionality that would allow a drag and drop object to be copied.  In the beginning, after thinking about it for a bit, I decided that the data structure should include a method for copying an element, and that it should be pretty easy to find examples of Clone methods on the big wide world of the Internets.  When it came time to write it out, I ran into a few walls.  Even my wife, who has a natural gift for finding resources, had trouble finding examples that were similar enough to our situation.  

To understand it, consider [what we have](https://github.com/one1lion/another-blazor-dragdrop-component/wiki/02e-Building-Up-Data-Structure).  Every (custom-defined) object in our Drag and Drop universe can be traced back to the `IDragAndDropElement` interface.  The first decision to make (concerning the `Clone` method) was where to put it.  We made the decision that anything that implements `IDragAndDropElement` should have a `Clone` method.  Well that's easy.  Just have `IDragAndDropElement` extend `ICloneable`, which will require that all types that implement it must define the `Clone` method.  That is only four implementations currently, not including the two that I am on fence about.  It also means this would be the case for anyone else that wanted to use this data structure and create their own implementation of something derived from `IDragAndDropElement`.  

I really want to make this easy to implement and extend, so we threw some more thought at the problems.  By this point, I had forgotten that the underlying problem was to make a Drag And Drop component.  It was now: How to make a data structure that fully represents a universe centered around the idea of "Drag and Drop".  One that would allow another developer to define their own elements for.  We pressed on, following my drive to solve that problem.

My next decision was following the pattern of the `AddChild`, et al, decision.  That is, I wanted the `Clone` method to be a default interface method (what I have been calling 'predefined methods') of the `IDragAndDropElement` interface.  This had several iterations, but my wife and I went through it slowly.  (By the way, she would not label herself as a developer, but she is an amazing pair programmer.)  We started with defining the algorithm for how an `IDragAndDropElement` should be cloned.  The "short" of it is:
- Instantiate a new instance of the concrete type
- For each property of the concrete type
  - if it is a primitive or value type (including things like string, DateTime, decimal): simply copy the value of `this`'s corresponding property into the clone's corresponding property
  - if it is anything that is derived from an `IDragAndDropElement`: set the clone's property value equal to a clone of `this`'s corresponding property (that is, set the clone's property's value to the result of invoking the `Clone` method of `this`'s property's value)
  - if it is anything that implements IList: 
    - check if the value of the property is null, if so, return null; otherwise
    - instantiate a new object of the current property's type
    - for each child in `this`'s property's list, add a clone of it but using that in this algorithm (recursively call this method on that property).  Note that this would work for a property that is a List<IDragAndDropElement>, since that will be picked up by the first case.  That is, each element would ultimately have its `Clone` method invoked.
  - if it is anything that implements ICloneable: use the `Clone` method to create a copy of `this`'s property's value
  - if it is anything that implements ISerializeable: serialize it using the widely accepted process for deep cloning an object to create a copy of `this`'s property's value
  - for any other type (which means it should be a reference type that does not have a `Clone` method and is not Serializable): use reflection to create a copy of `this`'s property's value

In the end, we ended up writing the default `Clone` method as the code below and added a `private object ClonePropValue(object propVal, Type propType)` method for executing the algorithm.

```csharp
    /// <summary>
    /// Creates a deep copy of this element
    /// </summary>
    /// <typeparam name="TDragAndDropElement">
    /// The implemented type if <see cref="DragAndDrop.Components.Interfaces.IDragAndDropElement"/>
    /// </typeparam>
    /// <returns>A deep copy of this element.  This includes a copy of any reference elements</returns>
    /// <remarks>
    /// An implementation of IDragAndDropElement or derivation should include a Clone() method that
    /// does not have any parameters and is not Generic.  It should wrap this method specifying its
    /// own type as the generic type.  E.g.:
    /// <code>
    /// public DragAndDropContainerViewModel Clone() {
    ///   return ((IDragAndDropElement)this).Clone<DragAndDropContainerViewModel>();
    /// }
    /// </code>
    /// </remarks>
    // TODO: Find a way to require a Clone() method to return the specific implementation's type
    public TDragAndDropElement Clone<TDragAndDropElement>() where TDragAndDropElement : IDragAndDropElement {
      // Create a new instance of TDragAndDropElement that will be the copy of this element
      var cloneOfElement = (TDragAndDropElement)Activator.CreateInstance(typeof(TDragAndDropElement));

      // Get all of the properties for this element
      var props = cloneOfElement.GetType().GetProperties();

      foreach (var prop in props) {
        if (!prop.CanWrite) { continue; }

        if (prop.PropertyType.GetTypeInfo().ImplementedInterfaces is { }
            && prop.PropertyType.GetTypeInfo().ImplementedInterfaces.Contains(typeof(IDragAndDropElement))
            && prop.Name == "Parent") {
          // We may want to set this equal to the parent of the element being cloned
          //   e.g. prop.SetValue(cloneOfElement, prop.GetValue(this));
          continue;
        }

        try {
          var curPropVal = prop.GetValue(this);
          var cloneOfPropValue = ClonePropValue(curPropVal, prop.PropertyType);
          prop.SetValue(cloneOfElement, cloneOfPropValue);
        } catch {
          // TODO: handle the clone of the child property failing
          // for now, set the value of the property of the clone to the original value of the property
          prop.SetValue(cloneOfElement, prop.GetValue(this));
        }
      }

      return cloneOfElement;
    }
```

