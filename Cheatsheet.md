## ROS

### Stack
```bash
ros2 launch mep3_bringup robot_launch.py color:=purple namespace:=big bt:=false nav:=false regulator:=false strategy:=first_strategy
```
While testing there is no need to run the whole ROS stack, it is safer and faster.
For example, if you are testing the motion then you can turn off the behavior tree (`bt:=false`).
Or, if you are testing a strategy with servos only then you don't need the navigation (`nav:=false regulator:=false`).

## Linux

### Change Hostname
```bash
hostnamectl set-hostname $NEW_HOSTNAME
hostnamectl
```

### Manage Users
```bash
sudo useradd --create-home $NEW_USERNAME
sudo passwd $NEW_USERNAME
```

### Configure WiFi
```bash
sudo vim /etc/netplan/*.yaml
sudo netplan apply
```

### Authentification
You don't need a password to login into a Raspberry Pi, you can use a public-private key pair. Append the content of the `~/.ssh/id_rsa.pub` file (host) to the `~/.ssh/authorized_keys` file (Raspberry Pi).