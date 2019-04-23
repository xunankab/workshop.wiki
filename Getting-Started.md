Welcome to the XunanKab Workshop Wiki!

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ git clone https://github.com/xunankab/workshop.git
```

## Copter

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/Copter
- ~/workshop/core/copter

```sh
user@workstation:~$ cd ~/workshop/core/copter
```

```sh
user@workstation:~/workshop/core/copter$ docker build -t user/core-copter -f Dockerfile.copter .
```

## Dronekit

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/DroneKit
- ~/workshop/core/dronekit

```sh
user@workstation:~$ cd ~/workshop/core/dronekit
```

```sh
user@workstation:~/workshop/core/copter$ docker build -t user/core-dronekit -f Dockerfile.dronekit .
```

## Task Id

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Tasks/Id
- ~/workshop/task/id

```sh
user@workstation:~$ cd ~/workshop/task/id
```

```sh
user@workstation:~/workshop/task/id$ docker build -t user/task-id -f Dockerfile.id .
```

## Task Attributes

```sh
user@workstation:~$ cd ~/workshop/task/attributes
```

```sh
user@workstation:~/workshop/task/attributes$ docker build -t user/task-attributes -f Dockerfile.attributes .
```

## Task Take Off

```sh
user@workstation:~$ cd ~/workshop/task/takeoff
```

```sh
user@workstation:~/workshop/task/takeoff$ docker build -t user/task-takeoff -f Dockerfile.takeoff .
```