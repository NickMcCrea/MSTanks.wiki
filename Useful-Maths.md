Here are some useful functions (drawn from the C# sample bot) that you'll probably need to translate into your own implementation.

Given a position (x1,y1), and a second position (x2,y2), give us the 0-360 heading that points from (x1,y1) to (x2,y2).

```C#
private float GetHeading(float x1, float y1, float x2, float y2)
{
   float heading = (float)Math.Atan2(y2 - y1, x2 - x1);
   heading = (float)RadianToDegree(heading);
   heading = (heading - 360) % 360;
   return Math.Abs(heading);
}

private double RadianToDegree(double angle)
{
   return angle * (180.0 / Math.PI);
}

```

Given a heading A, and a desired heading B, how do we know whether to turn left or right to reach it? Note, the server does this for you if you use the TurnToHeading message, but you may also want more manual control occasionally.

```C#
bool IsTurnLeft(float currentHeading, float desiredHeading)
{
    float diff = desiredHeading - currentHeading;
    return diff > 0 ? diff > 180 : diff >= -180;
}
```


You will want to calculate the distance between two coordinates, e.g. to find the closest pickup to your position. This function will return the distance between any two (X,Y) coordinates.

```C#
private float CalculateDistance(float ownX, float ownY, float otherX, float otherY)
{
     float headingX = otherX - ownX;
     float headingY = otherY - ownY;
     return (float)Math.Sqrt((headingX * headingX) + (headingY * headingY));
}
```


