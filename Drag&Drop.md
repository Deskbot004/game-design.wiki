The Drag&Drop System consists of three Components/Scripts: Draggable, Droppable and DefaultDroppable.

## Draggable
This is a standalone Script that can be attached to any Object with a 2D Collider (and a parent-object that implements Default Droppable, see below) in order to enable dragging.

### Process of Dropping a Draggable
1. When the player lets go of a Draggable, the Script searches for a Droppable that overlaps with it
    * _If at least one Droppable is found_: The first found Droppable is saved as destination Droppable ("newDroppable")
    * _No Droppable Overlap_: The default Droppable becomes the destination Droppable
2. Script compares newDroppable with the Droppable that the Draggable started in
    * _If they are the same_: Nothing happens and the Draggable is restored to its starting position
    * _Else_: The **OnDrop()** function of the newDroppable is called
        * _If it's successful_: The **OnLeave()** function of the starting-Droppable is called
        * _Else_: Nothing happens and the Draggable is restored to its starting position

## Droppable
This is an interface that must be implemented by an object with a 2D Collider into which you can drop a Draggable. It can't be a standalone Script, as every type of Droppable object does something else with the received Draggable. An Droppable Object needs to be on the "Droppable" layer, in order to be detectable by a Draggable. It also needs to be a child of its corresponding DefaultDroppable.

### Functions
* **bool OnDrop(Draggable)**: Is called if the Draggable has not started on this object and is dropped into it.
  * Input: Draggable Object that was let go above this Droppable
  * Output: bool, whether this Droppable has successfully accepted the Dragable
* **OnLeave(Draggable)**: Is called after a Draggable inside this object was successfully transfered to another Droppable Object
  * Input: The transfered Draggable

## DefaultDroppable
Also an interface that inherits from Droppable. It doesn't have it's own functions but is used to differentiate from a normal Droppable. If a Draggable exists in the scene, then (exactly*) one of the Draggable's parent-objects must implement this interface. It handles the case, that a Draggable is dropped over "void-space", meaning when there is no collision with a Droppable. This object should <u>not</u> be on the Droppable layer.

*If there is more than one, then the first one that's found is used