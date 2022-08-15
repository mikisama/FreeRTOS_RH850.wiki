### Define ISR

1. Define ISR functions
    ```c
    void ISR_0x4a(void)
    {
        /* code for 0x4a interrupt */
    }

    void ISR_0x4b(void)
    {
        /* code for 0x4b interrupt */
    }
    ```
2. Add ISR functions to `FreeRTOS_RH850/sample/ISRHandler.c`
    ```c
    void vISRHandler(unsigned long eiic)
    {
        switch (eiic)
        {
        case 0x104a:
            ISR_0x4a();
        case 0x104b:
            ISR_0x4b();
        case 0x104c:
            xPortSysTickHandler();
            break;
        }
    }
    ```
