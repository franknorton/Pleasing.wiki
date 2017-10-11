## Easing

Easing is at the core of tweening and motion graphics / animation in general. Pleasing includes a single file easing class that handles basic easing curves as well as custom cubic Bezier curves.

### Basics

Use any of the built in easing functions for quickly adding some smoothness to your graphics.

```csharp
var value = 100;
var percentComplete = 0.5; //A float from 0-1
var easedPercent = Easing.Ease(EasingFunction.CubicInOut, percentComplete); 
value = value * easedPercent;

//Alternate method not using enum.
var easedPercent = Easing.Cubic.InOut(value);
```

Pleasing contains quick access to all of [Robert Penner's easing functions:](http://robertpenner.com/easing/)

* Linear

*The following come with In / Out / InOut versions.*

* Quadratic
* Cubic
* Quartic
* Quintic
* Sinusoidal
* Exponential
* Circular
* Elastic
* Back
* Bounce

### Advanced

Take control of easing and get that custom motion you've been looking for using Cubic Bezier curves.

```csharp
var value = 100;
var percentComplete = 0.5;
var easedPercent = Easing.Bezier(percentComplete, 0.3f, 0.75f, 0, 1);
value = value * easedPercent;
```