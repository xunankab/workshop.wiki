Welcome to the XunanKab Workshop Wiki!

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ git clone https://github.com/xunankab/workshop.git
```

```sh
user@workstation:~$ cd ~/workshop/core/copter
```

## Copter

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/Copter
- ~/workshop/core/copter

```sh
user@workstation:~/workshop$ docker build -t user/core-copter -f core/copter/Dockerfile.copter .
```

## Dronekit

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/DroneKit
- ~/workshop/core/dronekit


```sh
user@workstation:~/workshop$ docker build -t user/core-dronekit -f core/copter/Dockerfile.dronekit .
```

## Task Id

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Tasks/Id
- ~/workshop/task/id

```sh
user@workstation:~/workshop$ docker build -t user/task-id -f task/id/Dockerfile.id .
```

## Task Attributes

```sh
user@workstation:~/workshop$ docker build -t user/task-attributes -f task/attributes/Dockerfile.attributes .
```

## Task Take Off

```sh
user@workstation:~/workshop$ docker build -t user/task-takeoff -f task/takeoff/Dockerfile.takeoff .
```

## Task Go To

```sh
user@workstation:~/workshop$ docker build -t user/task-goto -f task/goto/Dockerfile.takeoff .
```