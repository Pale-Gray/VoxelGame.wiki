## GUI Basics

GUI is pretty simple for this game.

The most basic GUI class is as shown:
```cs
public GUIElement(float x, float y, float w, float h, OriginType originType, Texture texture, Vector4i texturePortion)
```

***

There are many parameters present, so let's break it down.

The first four parameters define **RELATIVE** position and **ABSOLUTE** dimensions using floats.
> _Relative position means that the position you define in the parameters only goes from 0 to 100, and not screen-space coordinates._  
  
> _The dimensions, or size of the element is in pixels, not relative coordinates._

`x` : defines the X position of the element.  
`y` : defines the Y position of the element.  
`w` : defines the width of the element in pixels.  
`h` : defines the height of the element in pixels.  

The other parameters are different.  

`originType` : defines the origin mode of the element.  
Currently, there are 5 origin modes.  

`OriginType.Center` : makes the origin set at the center of the element.  
`OriginType.TopLeft` : makes the origin set at the top left of the element.  
`OriginType.TopRight` : makes the origin set at the top right of the element.  
`OriginType.BottomLeft` : makes the origin set at the bottom left of the element.  
`OriginType.BottomRight` : makes the origin set at the bottom right of the element.  

Lastly, the two parameters left.  

`texture` : the texture that the element will recieve. If you do not have a texture or wish to provide none, set `texture` to `GUIElement.NullTexture`.  
`texturePortion` : defines the portion of the texture you want to be put onto the element. This is only used if you are using an atlas texture for your element. If you are not using an atlas texture, set `texturePortion` to `GUIElement.Null`.  

That is it for all of the parameters. Now it is to explaining the methods.  

## GUI functions  

```cs 
public void SetRelativePosition(Vector2 relativePositionInPercentage)
```  

This will change the relative position of the element in the pre-defined relative position you provided when creating a new element.  
