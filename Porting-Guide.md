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
4. Setup OSTMx in `FreeRTOS_RH850/freertos/portable/GCC/RH850/port.c` (GCC and OSTM0 for example)
    ```c
    void vPortSetupTimerInterrupt(void)
    {
        /* 1. Setup ICOSTM0 */
        /*    clear interrupt flag */
        /*    unmask interrupt */
        /*    direct vector method */
        /*    interrupt priority lowest */

        /* 2. Setup OSTM0 */
        /*    make the frequency of OSTM0 as `configTICK_RATE_HZ` */
    }
    ```
5. Setup TAUxy in `FreeRTOS_RH850/sample/tests/IntQueueTimer.c` (TAUJ0 for example)
    ```c
    void vInitialiseTimerForIntQueueTest(void)
    {
        /* 1. Setup ICTAUJ0I0 */
        /*    clear interrupt flag */
        /*    unmask interrupt */
        /*    direct vector method */
        /*    interrupt priority first highest */

        /* 2. Setup ICTAUJ0I1 */
        /*    clear interrupt flag */
        /*    unmask interrupt */
        /*    direct vector method */
        /*    interrupt priority second highest */

        /* 3. Make the period of timer 0 slightly longer than the period of timer 1 */

        /* 4. start the two timers of TAUJ0 */
    }

    void INTTAUJ0I0_IRQHandler(void)
    {
        /* 5. clear timer 0 interrupt flag */
        RFTAUJ0I0 = 0;

        portEND_SWITCHING_ISR(xFirstTimerHandler());
    }

    void INTTAUJ0I0_IRQHandler(void)
    {
        /* 6. clear timer 1 interrupt flag */
        RFTAUJ0I1 = 0;

        portEND_SWITCHING_ISR(xSecondTimerHandler());
    }
    ```

6. Make sure the `eiic` matches the IRQHandler in `FreeRTOS_RH850/sample/ISRHandler.c`. 
    ```c
    void vISRHandler(unsigned long eiic)
    {
        switch (eiic)
        {
        case 0x1048:
            INTTAUJ0I0_IRQHandler();
            break;
        case 0x1049:
            INTTAUJ0I1_IRQHandler();
            break;
        case 0x104c:
            xPortSysTickHandler();
            break;
        }
    }
    ```
7. Build and download.
