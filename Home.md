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
