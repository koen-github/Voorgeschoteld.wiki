# Own OpenOV API server

When making requests to http://v0.ovapi.nl/ it's not allowed to do that x-times a day.
So maybe we should run a local copy of all the OV-data on the Raspberry PI.

When running a copy of the OV-data, the server load will be much lower for ovapi.nl
We still get up to date information from OpenOV, but in a different way.


See this project for more information: https://github.com/skywave/KV78Turbo-OVAPI/wiki