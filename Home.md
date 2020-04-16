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

The performance for this approach is O( n(n-1)/2 )  = 0.5n^2 - 0.5n
