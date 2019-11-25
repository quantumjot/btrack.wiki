## Importing data in to BayesianTracker

Data is passed to BayesianTracker in three formats:
1. PyTrackObject
2. HDF5 files 
3. JSON files

The basic structure is the same for all of these. Details are below:

---

### Native PyTrackObject usage

In the simplest form, a set of objects to track can be described using `btypes.PyTrackObject` primitives. In this example, we make a list of objects, that can be passed to the tracker:

```python
import btrack
from btrack.btypes import PyTrackObject

obj = PyTrackObject()
obj.ID = 1                # NOTE(arl): each object should have a unique ID
obj.x = 10.0
obj.y = 5.0
obj.z = 0.0
obj.t = 0 
obj.label = 0
obj.dummy = False 
obj.states = 1

# make a list of objects to pass to the tracker
objects_to_track = [obj]

with btrack.BayesianTracker() as tracker:
    # configure tracker 
    ... 

    # add your objects 
    tracker.append(objects_to_track)

    # track them 
    tracker.track()



```



### JSON usage

```json
{
  "Object_203622": {
    "x": 554.29737483861709,
    "y": 1199.362071438818,
    "z": 0.0,
    "t": 862,
    "label": "interphase",
    "states": 5,
    "probability": [
      0.996992826461792,
      0.0021888131741434336,
      0.0006106126820668578,
      0.000165432647918351,
      4.232166247675195e-05
    ],
    "dummy": false
  }
}
```

### HDF5 usage
