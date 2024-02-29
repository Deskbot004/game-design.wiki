# TL;DR: How to animate something in game
1. Select the type of Animation (T) you need from Scripts/Animation/SpecificAnimations. If the animation you need doesn't exist yet, tell me (-Julia) and I'll create one.
2. Create an object of that animation (anim) by calling the static function AnimationHandler.CreateAnim\<T\>()
3. Initialize it by calling anim.Init()
4. (Optional) Change it's options by calling anim.Options(). Not all Animations have options.
5. Hand the Animation back to the AnimationHandler by calling one of it's Queue Functions. In most cases you'll want to call AnimationHandler.QueueAnimation(anim) if it's an animation for the player or AnimationHandler.QueueAnimation(anim, AnimationQueueName.ENEMY), if it's an animation for the enemy. For more options, see AnimationHandler down below.

Example: Moving a list of cards to the discardpile  
```
MoveCardAnim anim = AnimationHandler.CreateAnim<MoveCardAnim>();
anim.Init(listOfCards, discardpile.transform);
anim.Options(moveTime: 0.5f, disableOnArrival: true);
AnimationHandler.QueueAnimation(anim);
```

# Animation System

There are two main components in the Animation System: The AnimationHandler and the Animations themselves. 

## Animations
An Animation is a base class for Specific Animations. Each Specific Animation can do one specific thing, like moving cards, flipping cards, arranging them in the hand, opening/closing the attach mode and so on. An Animation has fields that are mandatory and need to be initialized with its Init function and fields that are optional and have a default value, which can be changed with the Options function.

While each Animation has a Play function, it should never be called! Instead the animation should be given to the AnimationHandler. Only the Init and Options function should be called.

## AnimationHandler
The AnimationHandler is a static class that manages all Animations and makes sure they are played at the correct time, in the correct order. It has a main queue and a list of off queues. Each queue plays its animations one after another, parallel to and independently of other queues. There are multiple possibilities to queue an Animation:

1. **QueueAnimation(anim)** - Queues the animation to the main Queue
2. **QueueAnimation(anim, queueName)** - Queues the animation to the offQueue queueName. Use the AnimationQueueNames enum to select a queue.
3. **PlayParallelToLastQueuedAnim(anim)** - Adds the anim to the last queued Animation to form an "Animation package". When it's the turn of that package, all animations inside are played in parallel and the next queued animation is only played, once every animation inside the package has finished playing (in the example below OpenAttachMode and FlipCards would play at the same time. ArrangeHand would play once both are done). This also works, if the last queued animation is already playing. However, it is not possible to play parallel animations that affect the same object. This is in order to avoid animation bugs. For that case a new Animation should be created.
4. **PlayParallelToLastQueuedAnim(anim, queueName)** - Same as above, but for an offQueue
5. **QueueAnimationExclusively(anim)** - This is for syncing between queues. It places a Pause at the end of each offQueue, then waits for all of them to reach the pause. Then it plays the animation on the mainQueue. When the animation is finished it resumes all queues.

![image](https://github.com/Deskbot004/game-design/assets/116302265/78073f79-3a3c-459a-a9c2-0170f72d1fa0)
__QueueAfterOffQueues was the old name of QueueAnimationExclusively__

Not yet implemented Queue options:  
- CutInLine - Places the Animation on top of a queue
- Interrupt - Interrupts the playing Animation
