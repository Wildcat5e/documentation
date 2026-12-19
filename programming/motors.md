# Motors

## IDs and Names

Phoenix Tuner X can be used to set IDs and Names for the motors. IDs just need to be unique and shouldn't be changed except when you first set up. IDs are used to identify motors in code.

## Persistent Configuration

The TalonFX Falcon 500 motors have motor controllers that can store persistent configurations for advanced functionality such as onboard PID and feedforward. You can and should reset the motors to factory default settings using Phoenix Tuner X before taking apart the robot and before using a newly built robot.

In the `2026-rebuilt-repo` there is a `HardwareUtils` file with multiple functions for modifying persistent configuration. As parameters, they take in a config variable (such as a double for gear ratio) and as many motors as you'd like configured.

### Example: Gear Ratio

To change the gear ratio of a motor, you generate a blank `FeedbackConfigs`, refresh it with the motor's configurator, update the `SensorToMechanismRatio` variable belonging to that `FeedbackConfigs` object with the gear ratio value, and apply the `FeedbackConfigs` with the motor configurator.

It should be noted that `TalonFXConfiguration` is the full configuration for a motor and `FeedbackConfigs` is just one of multiple "sections" of the configuration. The motor's configurator can handle any of these "sections" and even an entire `TalonFXConfiguration` in the same way with refresh loading the motor's configuration and apply writing to the motor's configuration.

### Important Notice

Because Java objects are references, you must be cautious when updating the motor configuration using objects such as `FeedbackConfigs` or `Slot0Configs`, especially when using them within a `TalonFXConfiguration`. For example, if you replace the `Slot0Configs` variable of a `TalonFXConfiguration` and then refresh that `TalonFXConfiguration` from a motor, the values in that `Slot0Configs` will be updated, including anywhere else you have a variable referencing that object.

The [`2026-rebuilt-repo` code had a flaw in the `applyFeedforward()` function of the `HardwareUtils` file](https://github.com/Wildcat5e/2026-rebuilt-robot/blob/44d1e15e8261d6c39f027460a977ae99d29a88f2/src/main/java/frc/robot/utilities/HardwareUtils.java#L52-L59) due to the way the `TalonFXConfiguration` variable `config` was shared between loops but all the values were replaced at the start of a loop and this would also replace the values of the `Slot0Configs` variable `feedforwardConfig` due to it being contained in the `TalonFXConfiguration` variable `config`. The flaw resulted in the first motor being configured correctly while the latter motors received no config change.
