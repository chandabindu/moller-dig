# Database variables for the supplied GEM configuration


## Global settings

| Setting | Supplied value | Meaning and use | Reasonable values / notes |
| --- | --- | --- | --- |
| `Rseed` | `0` | Random seed for noise/crosstalk/etc. | 0 will have ROOT generate a random seed |
| `TriggerJitter` | `3.0` | Currently unused | Currently unused |
| `detectors_list` | `mollergem` | Detector to construct | `mollergem` will select detectors 300-327 from remoll |

## GEM setup and geometry

| Setting | Value | Meaning and use | Reasonable values / notes |
| --- | --- | --- | --- |
| `NPlanes_mollergem` | `56` | Number of readout planes. Note that a readout plane refers to one set of strips, either U or V | 56 will cover all 28 GEMs |
| `gatewidth_mollergem` | `400` ns |  Currently unused | Currently unused |
| `nlayers_mollergem` | `4` | Number of layer z positions expected in `mollergem_layer_z`. | Must match the number of z positions |
| `mollergem_layer_z` | `0.0 0.395 0.605 1.0` | Positions of active layers | In meters. See [remoll](https://github.com/JeffersonLab/remoll/blob/develop/geometry/tracking/GEMTSDetectors.gdml#L15-L18)|
| `layer_mollergem` | `1`, `2`, `3`, `4` | Layer label assigned to each module | Use the actual layer IDs corresponding to the readout-plane ordering. Values are stored on each plane but do not currently alter the strip response or appear in the output tree. |
| `nstrips_mollergem` | `605` | Number of strips on each readout plane; must contain exactly `NPlanes_mollergem` | MOLLER GEMs have 5 sets of 121 strips for each U and V |
| `offset_mollergem` | U:`-0.047`, V:`0.047` | Strip offset conversion between strip 0,0 coordinates and geometry center of detector | Note: There is currently a sign difference between this value here and in the digitized DB and in the real DB. Still need to investigate |
| `RO_angle_mollergem` | U:`166.75`, V:`-166.75` degrees | Angle of strip from local x-axis | MOLLER GEM strips are offet by 26.5 deg to eachother and +-166.75 from local x axis|

## GEM timing and electronics settings

| Setting | Supplied value | Meaning and use | Reasonable values / notes |
| --- | --- | --- | --- |
| `triggeroffset_mollergem` | `120.8`, `122.12`, `122.82`, `124.14`  | Per-chamber trigger/readout timing offset | In ns, taken as 120.8 + c*deltaZ. Array order must match the hit module numbering (`detector ID - 300`). |
| `gain_mollergem` | `20.0` | Gain of avalanche is given as sampled from gaussian with mean 8e3 * gain_mollergem | Not sure |
| `ZsupThr_mollergem` | `240.0` | A positive value turns on zero suppression. Threshold on ADC stripsum. | Probably use the same value as in your replay DB |
| `commonmode_array_mollergem` | `500.0` | Noise mean | Not sure |

## Array lengths and ordering

The arrays must correspond to the same plane/module ordering used by remoll and
the code:

- `layer_mollergem`, `nstrips_mollergem`, `offset_mollergem`, and
  `RO_angle_mollergem`: `NPlanes_mollergem`
- `triggeroffset_mollergem`: `NPlanes_mollergem / 2`
- `gain_mollergem`: `NPlanes_mollergem / 2` or single value. Single value will be used for all planes
- `mollergem_layer_z`: `nlayers_mollergem`
- `commonmode_array_mollergem`: Probably should be either one or NAPV = NPlanes_mollergem*5
