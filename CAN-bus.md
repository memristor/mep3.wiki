## Kernel Module Configuration

1. Add the following configuration to the `/boot/firmware/usercfg.txt` file:
    ```bash
    # CAN bus
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
    ```
2. add the following to the `/boot/firmware/syscfg.txt` file:
    ```config
    dtparam=spi=on
    ```
3. and restart the Raspberry Pi to apply the configuration.

## Getting the `can0` Interface

At the boot, the CAN bus interface is not active.
The `driver_launch.py` will make sure the CAN interface is up (see [here](https://github.com/memristor/mep3/blob/f903e789915752b8b116f419a0b5a1c1427fa9e6/mep3_driver/launch/driver_launch.py#L15-L27)).

To get the interface manually you can run:
```bash
sudo ip link set can0 up type can bitrate 500000 restart-ms 100 sjw 3
sudo ip link set can0 txqueuelen 100
```

Alternatively, you can configure the `/etc/network/interfaces` file to get the CAN interface automatically at the boot time:
```config
auto can0
iface can0 inet manual
    pre-up /sbin/ip link set can0 type can bitrate 500000 triple-sampling on restart-ms 100
    up /sbin/ifconfig can0 up
    down /sbin/ifconfig can0 down
```


## Debugging

There is a very useful tool `can-utils` for debugging a CAN communication:
```
sudo apt install can-utils
```

Use `candump can0` to receive CAN messages and for example `cansend can0 00006C00#01` to send a CAN message.