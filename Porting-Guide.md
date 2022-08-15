### Porting Guide

1. Use your device's `iodefine.h` to replace the old ones in `FreeRTOS_RH850/sample/include/iodefine.h`.
2. Setup the peripherals in `FreeRTOS_RH850/sample/main.c`.
    ```c
    void prvSetupHardware(void)
    {
        /* 1. Setup MainOSC */

        /* 2. Setup PLL */

        /* 3. Setup CPU Clock */

        /* 4. [optional] Setup LED Port */

        /* 5. set EBASE.RINT */
    }
    ```

    ```c
    void vMainToggleLED(void)
    {
        /* 6. [optional] Toggle LED Port */
    }
    ```
3. Configure `configCPU_CLOCK_HZ` according to the frequency of CPU Clock set in step 2 in `FreeRTOS_RH850/sample/include/FreeRTOSConfig.h`.
    ```c
    #define configCPU_CLOCK_HZ                    (80000000U)
    ```
4. Build and download.
