```sh
user@workstation:~$ cd ~/
```

# Flight Code

```sh
user@workstation:~$ cd ~/workshop/
```

## PX4

```sh
user@clustertic:~/workshop$ bash vehicle.sh -i powerup -s 172.17.0.1 -n quintanaroo -m 2 -g 15552
```

# Ground Control Station

## QGroundControl

1. [Download and install](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html)
2. Connect using Drone IP Address: 138.197.220.104:6762

# Developer API

```sh
user@workstation:~$ cd ~/workshop/
```

## Dronekit

```sh
user@clustertic:~/workshop$ docker run user/task-id tcp:138.197.220.104:6762 1
```