Welcome to the nrf5x_sdk wiki!

# TODO LIST:

1.将sdk_config.h中的选项都放到board/kconfig中

2.board/kconfig改为：

```
if BSP_USING_SOFTDEVICE
    source "packages/nrf5x_sdk-latest/Kconfig"
endif
```

3. BSAL层接入：

4. 蓝牙example

### peripheral

 - ble_app_beacon[已完成]:发送beacon广播 ()
 - ble_app_blinky: profile: [ble_lbs(nordic vendor) LED Button Service Server]

                  > uuid:128bit 

                  > button CCCD (NOTIFY, READ)

                  > LED CHAR (READ, WRITE)
