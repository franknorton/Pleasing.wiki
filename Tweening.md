# Tweening
Tweening is the concept of taking two values and animating the change from one to the other. Typically this involves smoothing the change along a curve so it either speeds up, slows down, or both over the course of the animation.

Tweening is primarily accessed through the static class `Tweening` .

### Basics

Tweening must be updated every frame, simply call `Tweening.Update()` in your game's update loop and pass in the `GameTime`.

```csharp
public void Update(GameTime gameTime)
{
  	Tweening.Update(gameTime);
}
```

##### One-off tweens

To tween a single value of a single object use `Tweening.Tween()`

```csharp
Tweening.Tween(player, "position", new Vector2(150, 150), 1500, Easing.Cubic.InOut, LerpFunctions.Vector2);
```

Here we decided to tween an object called `player` and it's property called `position`. We set it to tween to `new Vector2(150, 150)` over `1500` milliseconds or 1.5 seconds. We then specified an [easing function](Easing.md) and [LerpFunction](#lerp-functions).

This tween till begin immediately and once finished it will destroy itself.

##### Tween Timeline

The suggested approach to tweening is to create a tween timeline. 

The advantages are:

* Tween multiple properties of an object.
* Tween multiple objects in sequence.
* Choreograph and loop tweens.
* Delay and layer tweens together.

To use a tween timeline create a new one through `Tweening.NewTimeline()` 

```csharp
var timeline = Tweening.NewTimeline();

//There are two ways to tween properties.
//Method 1, passing the object and property name:
timeline.AddFloat(objectToTween, "propertyName")
	.AddFrame(1000, 100, Easing.Cubic.InOut);

//Method 2, using a custom setter function:
timeline.AddFloat(0, (x) => objectToTween.propertyName = x)
	.AddFrame(1000, 100, Easing.Linear);

timeline.Loop = true;
```

**Break-Down:** First we created a new timeline `Tweening.NewTimeline()`. After that we added properties and frames to the timeline. Finally we told the timeline to loop, which will have it repeat indefinitely once it completes.

There are two method to adding properties to a timeline.

**The first method** passes in the object and specific property you want to tween. Internally Pleasing uses reflection to access and set the value.

**The second method** relies on passing the initial value and a custom setter function. The setter function will be passed the updated values every frame and it is responsible for setting that value back on the object.

Both methods are good choices, with the reflection method being easier to use while the setter method allows setting more nested properties. 

###### Frames

A timeline is made up of multiple *frames*. Each frame describes what the value should be at a specific moment in time. The timeline will then interpolate the value between each frame according to the specified *[easing function](Easing.md)*\*

For example setting frame 0 to a float value of 111 and setting frame 1000 to a float value of 222 will result in 111 quickly interpolating to 222 over a one second period of time.

\**See the easing page of the wiki for more information on easing functions*. 

###### Property Types

Pleasing has built in support for many common types: float, Vector2, Color, etc. However, sometimes you may want to tween a custom type of your own. To accomplish this use the generic `AddProperty()` method and pass in a custom [LerpFunction](#lerp-functions) that describes how to tween from one state to another.

```
var timeline = Tweening.NewTimeline();
timeline.AddProperty(player, "transform", LerpTransform)
	.AddFrame(2500, new transform()
		{
			position = new Vector2(100, 100),
			rotation = 100f
		});
```

##### Lerp Functions

In order to tween values Pleasing must know **how** to tween them. To accomplish this, Pleasing has a concept of Lerp Functions (Linear Interpolation Functions) which are blocks of code that describe how to transition from one value to another.

Pleasing comes with several Lerp Functions available through `LerpFunctions.function`:

* Float
* Vector2
* Vector3
* Vector4
* Quaternion
* Rectangle
* Color

These LerpFunctions are also built into the Add methods of a tween timeline for ease-of-use (AddFloat, AddVector2, etc).

If you need to tween any other object simply create a custom LerpFunction like so:

```csharp
private class Circle
{
    public Vector2 Position;
    public float Rotation;
}
... 
LerpFunction<Circle> circleLerp = (start, end, progress) => 
{
 	return new Circle()
  	{
 		Position = Vector2.Lerp(start.Position, end.Position, progress),
   		Rotation = start.Rotation + (end.Rotation - start.Rotation) * progress
  	};
};
```

