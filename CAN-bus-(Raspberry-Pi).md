> [!IMPORTANT]  
> This configuration is only relevant for the Raspberry Pi shield.

## Kernel Module Configuration

1. Append the following configuration at the end of the `/boot/firmware/config.txt` file:
    ```bash
    # CAN bus
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
    ```
2. and restart the Raspberry Pi to apply the configuration.

## Getting the `can0` Interface

At the boot, the CAN bus interface is not active.
The `hardware_launch.py` will make sure the CAN interface is up (see [here](https://github.com/memristor/mep3/blob/f903e789915752b8b116f419a0b5a1c1427fa9e6/mep3_driver/launch/driver_launch.py#L15-L27)).

To get the interface manually you can run:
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