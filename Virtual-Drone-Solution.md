# Ground Control Station

## QGroundControl

1. [Download and install](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html)
2. Connect using Drone IP Address: 138.197.220.104:6762

# Developer API

## Dronekit

```sh
user@xunankab:~/bitol/VirtualDroneSolution/UseCases/XunanKab$ bash Vehicle.sh -i powerup -s 172.17.0.1 -n quintanaroo -m 2 -g 15552
```

```sh
user@xunankab:~/bitol/VirtualDroneSolution/UseCases/XunanKab$ docker run user/task-id tcp:138.197.220.104:6762 1
```