#  Saperating Axis Theorem collision detection preformance analysis

Content:
SAT Explained


## Usefull to know:
### Convex Shapes


![](https://github.com/kukash/Physics2D/blob/master/Images/concave%20vs%20convexv1.png)


All line segments formed from points of a convex polygon are fully contained within the polygon.

https://mathworld.wolfram.com/ConvexPolygon.html

### Dot product / 2D vector projection
https://matthew-brett.github.io/teaching/vector_projection.html


## Seperating Axis Theorem explained

The Separating Axis Theorem (SAT) states that if you can draw a line between two convex polygons they are not colliding.

![](https://github.com/kukash/Physics2D/blob/master/Images/satsquare.PNG)

In the Image above you can see visualized how two cubes can or cannot be separated by an axis.
To check whether or not a separating axis exists we project the two polygons on all the polygons axes normals. In the Image below we see the visualisation for the projection of one of the axes.

![](https://github.com/kukash/Physics2D/blob/master/Images/projection%201%2B2.png)

The algorithm needs to check multiple axes to determine that the shapes overlap, however if one of the projections do not overlap, we found a separating axis and the calculation can be stopped.


To determine the axes that we need to project onto we can just take the normals for each of the Polygons axes.
( normaloff(Vector2(x,y) ) = Vector2(-y,x))

We need to project the polygons on each axis:

```
//returns the info if the two colliders are overlapping
private CollisionInfo SATIntersection(Collider a, Collider b)
{
        CollisionInfo info = new CollisionInfo();
        foreach (Axis currentAxis in a.Axes)
        {
            Vector2 axis = currentAxis.AxisNormal;
            //returns the minimum and maximum Dot product between the axis and all the Vertices
            Tuple<float, float> minMaxA = ProjectShape.Project(axis, a.Info.vertices);
            Tuple<float, float> minMaxB = ProjectShape.Project(axis, b.Info.vertices);
            //checks if the projections overlap
            if (!ProjectShape.Overlap(minMaxA, minMaxB))
            {
                //stop collision detection if no Overlap was calculated
                info.hit = false;
                return info;
            }
        }
        //repeat for Axes of other Collider
        foreach (Axis currentAxis in b.Axes)
        {}
        //if this point is reached no seperating axis was found --> the two colliders overlap
        info.hit=true;
        return info;   
}
```
This "pseudo" code is basically all the core of what you need to determine collision between two colliders.


## Performance

The most basic approach to iterate over all objects that should be tested for collision is a double for loop:

```
  for (int i = 0; i < _SATColliders.Count; i++)
        {
            for (int j = i; j < _SATColliders.Count; j++)
            {
              // Call collision detection with both colliders
           }
        }
```

The amount of checks we have to do for this approach is O(n(n-1)/2).

On my machine With 180 (static) colliders I dropped below 60 frames per second. 

![](https://github.com/kukash/Physics2D/blob/master/Images/broteforce.PNG)

The framerate for the first ~100 Colliders does not really vary, but as you can see in the graph if you the framerate drops verry quickly after reaching a certain amount of colliders.
If we want to have a scene with alot of colliders we should concider improving this brute force approach.

A solution to this is to introduce the broad phase of collision detection.
The most simple broad phase is to seperate the colliders into a grid based on their position (polygons can be in multiple grid cells if they are positioned closely to a cell border).
Instead of checking for intersection with all colliders for all other colliders we only need to calculate the intersection for all colliders with all other colliders within each grid cell.

This can highly improve the collision detection performance if the grid cell size is tweaked appropriately.

In my example I created a 50x30 Grid with a cellsize of 10x10.

![](https://github.com/kukash/Physics2D/blob/master/Images/gridA.PNG)

![](https://github.com/kukash/Physics2D/blob/master/Images/gridB.PNG)


One downside to this approach is that you have to recalculate the grid position for all the non static colliders.
The above graphs all only use static objects.


Another problem can accure if you have alot of objects stacked in a tiny area. The performance of this approach is highly dependent on how many colliders end up in one grid cell, we want to keep the cells small enought that we do not have too many colliders in one cell and we want to keep the cells big enough that we won't end up having such small cells that every collider is so big that it is in multiple cells.


To fix this we can use Trees. 


## Further reads & resources
https://mathworld.wolfram.com/ConvexPolygon.html

https://matthew-brett.github.io/teaching/vector_projection.html

https://hackmd.io/@US4ofdv7Sq2GRdxti381_A/ryFmIZrsl?type=view

https://gamedevelopment.tutsplus.com/tutorials/collision-detection-using-the-separating-axis-theorem--gamedev-169

http://www.dyn4j.org/2010/01/sat/

http://buildnewgames.com/broad-phase-collision-detection/




