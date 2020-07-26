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

 - ble_app_bas： [ble_bas]: battery 管理服务   难度：*

>battery-level: (NOTIFY, READ)

 - ble_app_dis:  [ble_dis]: device information 服务  难度：*

>Manufacturer Name String (READ)

>Model Number String (READ)

>System ID (READ)

 - ble_app_blinky: profile: [ble_lbs(nordic vendor) LED Button Service Server]  nrf connect apk 测试  难度：***

> uuid:128bit 

> button CCCD (NOTIFY, READ)

> LED CHAR (READ, WRITE)

 - ble_app_bps: profile[ble_bps, ble_bas, ble_dis]  Blood Pressure Service 血压计 SPEC 标准profile  nrf tool 测试  难度：***

> spec blood pressure service

>blood press (INDICATE)

>blood pressure feature (READ)

 - ble_app_bms: profile[ble_dis nrf_ble_bms] Bond Management Service Sample Application,   难度：****
   这个是个标准的蓝牙profile，绑定相关的service(不常见)
  
 > bond management feature (READ)
 
 > bond management control point (extend props, WRITE)





