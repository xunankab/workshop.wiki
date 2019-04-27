Welcome to the XunanKab Workshop Wiki!

```sh
user@workstation:~$ cd ~/
```

```sh
user@workstation:~$ git clone https://github.com/xunankab/workshop.git
```

```sh
user@workstation:~$ cd ~/workshop
```

## Core: Copter

```sh
user@workstation:~$ cd ~/workshop/core/copter/
```

```sh
user@workstation:~/workshop/core/copter$ docker build -t user/core-copter -f Dockerfile.copter .
```

## Core: Dronekit

```sh
user@workstation:~$ cd ~/workshop/core/dronekit/
```

```sh
user@workstation:~/workshop/core/dronekit$ docker build -t user/core-dronekit -f Dockerfile.dronekit .
```

## Task: Id

```sh
user@workstation:~$ cd ~/workshop/task/id/
```

```sh
user@workstation:~/workshop/task/id$ docker build -t user/task-id -f Dockerfile.id .
```

## Task: Attributes

```sh
user@workstation:~$ cd ~/workshop/task/attributes/
```

```sh
user@workstation:~/workshop/task/attributes$ docker build -t user/task-attributes -f Dockerfile.attributes .
```

## Task: Take Off

```sh
user@workstation:~$ cd ~/workshop/task/takeoff/
```

```sh
user@workstation:~/workshop/task/takeoff$ docker build -t user/task-takeoff -f Dockerfile.takeoff .
```

## Task: Go To

```sh
user@workstation:~$ cd ~/workshop/task/goto/
```

```sh
user@workstation:~/workshop/task/goto$ docker build -t user/task-goto -f Dockerfile.takeoff .
```