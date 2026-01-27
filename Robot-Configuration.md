## Controller

* When using a roboRIO v1, the NI webserver must be disabled with the command `robotpy installer niweb disable` from a development virtual environment while connected to the target robot in order to ensure there is enough available memory on the device. Before reimaging the roboRIO for recovery or upgrade, the NI webserver will need to be enabled again with the command `robotpy installer niweb enable`.

## Networking
Following the requirements from: [WPILib Docs - Networking - Static IP Configuration](https://docs.wpilib.org/en/stable/docs/networking/networking-introduction/ip-configurations.html#on-the-field-static-configuration)

| Component | IP Address | Subnet Mask |
|-----------|-----------|-----------|
| Radio | `10.28.81.1` | FMS |
| roboRIO | `10.28.81.2` | 255.255.255.0 |
| Driver Station | `10.28.81.5` | 255.0.0.0 / 8 |
| Robot-Coprocessor-1 | `10.28.81.6` | 255.255.255.0 / 24 |
| Robot-Coprocessor-2 | `10.28.81.7` | 255.255.255.0 / 24 |

## Coprocessors
See: https://github.com/frc2881/Robot-Coprocessors