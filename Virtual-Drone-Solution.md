# Requirements

```sh
user@workstation:~$ cd ~/workshop/
```

# Flight Code: Arudpilot

> This is the flight computer

1. Run your drone flight computer via a Docker container (replace <name> with your name):

```sh
user@workstation:~/workshop$ docker run -it -p 5700:5762 -p 5701:5763 --name <name>-vehicle user/core-copter 1 19.239842 -103.721739 10 5764 14570
```

# Developer API: Dronekit

1. Go to the directory of the task you want to work with (e.g. attributes):

```sh
user@clustertic:~/workshop$ cd task-balam/attributes
```

2. _Build_ your Docker container for the drone task (replace <name> with your name):

```sh
user@clustertic:~/workshop/task-balam/attributes$ docker build -t <name>/task-attributes -f Dockerfile.attributes .
```

2. _Run_ your Docker container for the drone task (replace <name> with your name):

```
user@clustertic:~/workshop/task-balam/attributes$ docker run <name>/task-attributes tcp:172.17.0.1 5700 1
```

3. Build the Docker containers for the rest of the drone tasks:

- task-takeoff
- task-square

4. Run the Docker containers for the rest of the drone tasks:

```sh
user@workstation:~/workshop$ docker run user/task-takeoff tcp:172.17.0.1 5701 1 10
user@workstation:~/workshop$ docker run user/task-square tcp:172.17.0.1 5701 1 19.249749 -103.712630 5
```

# Ground Control Station: QGroundControl

1. [Download and install](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html)
2. Connect using Drone IP Address: 138.197.220.104:5762
