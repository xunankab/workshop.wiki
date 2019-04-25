```sh
user@workstation:~$ cd ~/
```

# Flight Code

```sh
user@workstation:~$ cd ~/workshop/
```

## PX4

```sh
user@workstation:~/workshop$ docker run -it -p 5762:5762 -p 5763:5763 --name quintanaroo-vehicle user/core-copter 2 19.239842 -103.721739 10 5764 14570
user@workstation:~/workshop$ docker run user/task-attributes tcp:172.17.0.1 5701 1
user@workstation:~/workshop$ docker run user/task-takeoff tcp:172.17.0.1 5701 1 10
user@workstation:~/workshop$ docker run user/task-square tcp:172.17.0.1 5701 1 19.249749 -103.712630 5
```

# Ground Control Station

## QGroundControl

1. [Download and install](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html)
2. Connect using Drone IP Address: 138.197.220.104:5762

# Developer API

```sh
user@workstation:~$ cd ~/workshop/
```

## Dronekit

```sh
user@workstation:~/workshop$ docker run user/task-id tcp:138.197.220.104:5763 1
```

# Development

```sh
user@clustertic:~/workshop/task-balam/attributes$ docker build -t balam/task-attributes -f Dockerfile.attributes .
```

```
user@clustertic:~/workshop/task-balam/attributes$ docker run balam/task-attributes tcp:172.17.0.1 5700 1
```