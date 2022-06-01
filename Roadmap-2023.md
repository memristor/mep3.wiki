## Developer GUI

Every year we have to define complex robot behaviors.
Given that robots are equipped with many degrees of freedom (for example 15+ DoF per robot in 2022) and there are dozens of subtasks it is very time demanding to define all key points.

As a part of this project, you will create a web user interface that displays the robot's state, allows joints to be manually controlled, starts the ROS application, and modifies the robot's behavior.
It will be a crucial tool for team members to build robot behaviors.

The interface should interact with our ROS application through a [WebSocket library](https://github.com/RobotWebTools/roslibjs).
The interface should be built in React.js or a similar framework.

- relevant issues: [#195](https://github.com/memristor/mep3/issues/195), [#110](https://github.com/memristor/mep3/issues/110)
- keywords: web, websocket, react, javascript, python, rete, xtermjs

## Improve System Design

We learned a lot from our current system and we have many ideas on how to improve it. Some objectives are:
- improve the startup speed,
- simplify usage of `<Navigate />` `<PreciseNavigate />`, and
- rely more on `ros2_control`.

The general objective is to improve performance, stability, and ease of use.

- relevant issues: [#218](https://github.com/memristor/mep3/issues/218), [#69](https://github.com/memristor/mep3/issues/69), [#223](https://github.com/memristor/mep3/issues/223)
- keywords: system design, c++, ros

## ArUco Localization

ArUco markers are placed on robots and all over the terrain. We can use them for robot localization.

The ArUco localization data should be combined with odometry to estimate pose using Kalman Filter (for the `map -> odom` transform).

- relevant issues: [#32](https://github.com/memristor/mep3/pull/32), [#46](https://github.com/memristor/mep3/pull/46), [#63](https://github.com/memristor/mep3/pull/63)
- keywords: photogrametry, kalman filter, computer vision, pose estimation

## Tests

The code style testing has to be fixed and we have to introduce at least system tests. The system tests should run the simulation in the CI, move the robot around, and verify whether the robot behaves as desired. In addition, if time permits, we should add unit tests as well.

- relevant issues: [#25](https://github.com/memristor/mep3/pull/25)
- keywords: testing

## Electronics

As part of the design improvements, we should collaborate on the new version of PCBs. For example, Dynamixel driver board.