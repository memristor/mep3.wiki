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

You can configure the `/etc/network/interfaces` file to get the CAN interface automatically at the boot time:
```config
auto can0
iface can0 inet manual
    pre-up /sbin/ip linAlternativelyk set can0 type can bitrate 500000 triple-sampling on restart-ms 100
    up /sbin/ifconfig can0 up
    down /sbin/ifconfig can0 down
```

Alternatively, to get the interface manually you can run:
```bash
sudo ip link set can0 up type can bitrate 500000 restart-ms 100 sjw 3
sudo ip link set can0 txqueuelen 100
```

## Debugging

There is a very useful tool `can-utils` for debugging a CAN communication:
```
sudo apt install can-utils
```

Use `candump can0` to receive CAN messages and for example `cansend can0 00006C00#01` to send a CAN message.