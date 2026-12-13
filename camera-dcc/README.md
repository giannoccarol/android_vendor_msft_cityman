# Camera module tuning files (DCC)

Read at build time by the device tree (`device/msft/cityman/camera-sensors/`);
nothing here is installed on the phone as it is.

| File | Module | Used by |
|---|---|---|
| `0AEACA05.dcc` | rear IMX230 | `imx230/generate-lumia20.py`: sensor register settings of the `lumia20` profile |
| `0A214000.dcc` | front VS6955 | `vs6955/generate-vs6955.py` (register settings) and `front-tuning/gen-front-ccm.py` (colour matrices) |
| `0C086101.dcc` | iris CK71IR | `ck71ir/generate-ck71ir.py`: sensor register settings |

The generators check each file against the SHA-256 they pin (also in
`SHA256SUMS`) and stop on any other file. `BoardConfig.mk` of the device tree
points `CITYMAN_CAMERA_{LUMIA20,FRONT,IRIS}_DCC` here; the variables can still
be set in the environment to use other copies.
