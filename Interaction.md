# Interaction

Double Click Zoom:

* Apply a zoom factor
* Apply resolution constraint for each double click

```
    var options = {constrained: true, animated: false};
    map.moveTo(center, map.getResolution() * factor, options)
```

Pinch Zoom:

* No resolution constraint while pinching
* Use CSS3 transforms?
* Apply resolution constraint when releasing mouse to determine the final resolution
* Animate to final resolution

(Alt) Drag Rotate:

* No rotation constraint while rotating
* Apply rotation constraint when releasing mouse to determine the final angle
* Animate to final angle

Mouse Wheel Zoom:

* Apply resolution constraint as the user scrolls

Map API:

