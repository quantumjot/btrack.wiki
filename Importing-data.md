## Importing data in to BayesianTracker

Data is passed to BayesianTracker in three formats:
1. PyTrackObject
2. HDF5 files 
3. JSON files

The basic structure is the same for all of these. Details are below:

---

### Native PyTrackObject usage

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
