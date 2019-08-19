# Using the global track optimizer

## Example configuration

Below is an example of a configuration for the global optimizer.

```json
"HypothesisModel": { 
  "name": "cell_hypothesis",
  "hypotheses": ["P_FP", "P_init", "P_term", "P_link", "P_branch", "P_dead"],
  "lambda_time": 5.0,
  "lambda_dist": 5.0,
  "lambda_link": 5.0,
  "lambda_branch": 5.0,
  "eta": 1e-150,
  "theta_dist": 5.0,
  "theta_time": 5.0,
  "dist_thresh": 10,
  "time_thresh": 3,
  "apop_thresh": 2,
  "segmentation_miss_rate": 0.1,
  "apoptosis_rate": 0.1,
  "relax": false }
```

The parameters are, as follows:
* `name` - this is the name of the model
* `hypotheses` - this is a list of hypotheses to generate for the optimizer 
* `lambda_time` - a scaling factor for the influence of time when determining initialization or termination hypotheses
* `lambda_dist` - a scaling factor for the influence of distance at the border when determining initialization or termination hypotheses
* `lambda_link` - a scaling factor for the influence of track-to-track distance on linking probability
* `lambda_branch` - a scaling factor for the influence of cell state and position on division (mitosis/branching) probability
* `eta` - default low probability
* `theta_dist` - a threshold (in pixels) for the distance from the edge of the FOV to add an initialization or termination hypothesis
* `theta_time` - a threshold (in frames) for the time from the beginning or end of movie to add an initialization or termination hypothesis
* `dist_thresh` - bin size for considering hypotheses
* `time_thresh` - bin size for considering hypotheses
* `apop_thresh` - number of apoptotic detections, counted consecutively from the back of the track, to be considered a real apoptosis
* `segmentation_miss_rate` - miss rate for the segmentation, e.g. 1/100 segmentations incorrect = 0.01
* `apoptosis_rate` - rate of apoptosis detections
* `relax` - disables the `theta_dist` and `theta_time` thresholds to create termination and intialization hypotheses


## Hypothesis types
### False positive (P_FP)

### Initializing (P_init)

### Terminating (P_term)