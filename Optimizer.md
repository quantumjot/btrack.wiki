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
* `lambda_time` - a scaling factor for the influence of time


## Hypothesis types
### False positive (P_FP)

### Initializing (P_init)

### Terminating (P_term)