# Motors

## Setup

### IDs and Names

Phoenix Tuner X can be used to set IDs and Names for the motors. IDs just need to be unique and shouldn't be changed except when you first set up.

### Persistent Configuration

As of 2026, we modify the configuration on the motor controller for the TalonFX Falcon 500 motors. You can and should reset these to default factory settings before taking apart and before using a newly built robot. You can do this through Phoenix Tuner X

#### Important Notice

Because Java objects are references and stuff, the `2026-rebuilt-repo` code has a flaw in the hardware utilities for setting motor configurations on the motor specifically for the feedforward config due to the config value being passed in as an object. The flaw is that the first motor gets the config applied while the latter ones do not due to the config getting reset.
