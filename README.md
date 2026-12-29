# Light Tracker

Moving heads follow a point picked on a map. Sits between the lighting board and the fixtures:

```
FLX S48 --Art-Net--> [light tracker] --Art-Net--> node(s)/fixtures
                          ^
                  web pages over a websocket
```

Every head not being followed is passed through untouched. A followed head has only its pan, fine pan, tilt, fine
tilt (and pan/tilt speed, where the mode has one) replaced; colour, dimmer, gobos etc. stay under the board's
control. "Full control" additionally forces the light on and white (dimmer, strobe open, colour mix reset). Each
head's control/reset channel is never written.

## Run

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/python -m pytest
.venv/bin/python -m tracker --web-host 0.0.0.0     # http://<this-machine>:8080
```
