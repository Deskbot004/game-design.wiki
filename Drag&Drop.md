The Drag&Drop System consists of two Components/Scripts: Draggable and Droppable.

## Draggable
This is a standalone Script that can be attached to any Object with a 2D Collider in order to enable dragging.

### Process of Dropping a Draggable
1. When the player lets go of a Draggable, the Script searches for all Droppables on the "Droppable" Layer that overlaps with it and sorts them by their Priority (lowest number to highest)
2. It goes through each Droppable and calls it's OnDrop Function. When the first Drop was successfull it stops and sets the new currentDroppable.
3. If no Drop was successfull it restores the old Position before the Draggable was picked up.

## Droppable
This is an interface that must be implemented by an object with a 2D Collider into which you can drop a Draggable. It can't be a standalone Script, as every type of Droppable object does something else with the received Draggable.  
**IMPORTANT**: An Droppable Object needs to be on the "Droppable" layer, in order to be detectable by a Draggable!

### Properties
* **bool DropActive**: When false, deactivates this Droppable
* **int Priority**: Should the Draggable overlap multiple Droppables, the one with higher Priority is chosen. Do not directly assign ints, use the DroppablePriority Enum instead (See Droppable Script)

### Functions
* **bool OnDrop(Draggable)**: Is called, if the Draggable has not started on this object and is dropped into it. You shouldn't call this manually! Instead use Draggable.DropInto(Droppable).
  * Input: Draggable Object that was let go above this Droppable
  * Output: bool, whether this Droppable has successfully accepted the Dragable
* **OnLeave(Draggable)**: Is called after a Draggable inside this object was successfully transfered to another Droppable Object
  * Input: The transfered Draggable