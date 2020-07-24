Welcome to the nrf5x_sdk wiki!

# TODO LIST:

1.将sdk_config.h中的选项都放到board/kconfig中

2.board/kconfig改为：

```
if BSP_USING_SOFTDEVICE
    config NRFX_CLOCK_ENABLED
    int "NRFX_CLOCK_ENABLED"
    default 1
    config NRFX_CLOCK_DEFAULT_CONFIG_IRQ_PRIORITY
    int "NRFX_CLOCK_DEFAULT_CONFIG_IRQ_PRIORITY"
    default 7
    config NRFX_CLOCK_DEFAULT_CONFIG_IRQ_PRIORITY
    int "NRFX_CLOCK_DEFAULT_CONFIG_IRQ_PRIORITY"
    default 7
    config NRFX_RTC_ENABLED
    int "NRFX_RTC_ENABLED"
    default 1
    config NRFX_RTC1_ENABLED
    int "NRFX_RTC1_ENABLED"
    default 1
    config NRF_CLOCK_ENABLED
    int "NRF_CLOCK_ENABLED"
    default 1
    config NRF_SDH_BLE_ENABLED
    int "NRF_SDH_BLE_ENABLED"
    default 1
    config NRF_SDH_ENABLED
    int "NRF_SDH_ENABLED"
    default 1
    config NRF_SDH_SOC_ENABLED
    int "NRF_SDH_SOC_ENABLED"
    default 1

endif
```
