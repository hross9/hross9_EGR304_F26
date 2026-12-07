---
title: Resources
---

The KiCad folder of the project can be found [here](https://github.com/user-attachments/files/35758935/PIC_HR.zip).
The MPLab folder of the project can be found [here](https://github.com/user-attachments/files/36008477/pcb_hr.X.zip)

```
#include "mcc_generated_files/system/system.h"
#include "stdio.h"

int main(void)
{
    SYSTEM_Initialize();
    UART1_Initialize();
    UART1_Enable();
    ADC_Initialize();
    ADC_Enable();
    uint16_t ADCResult;
    ADC_ChannelSelect(ADC_CHANNEL_ANA0);
    led_SetHigh();
    header7_SetHigh();
    __delay_ms(500);
    led_SetLow();
    header7_SetLow();

    while(1)
    {
       
        ADC_ConversionStart();
        while(!ADC_IsConversionDone()){
        }
        ADCResult = ADC_ConversionResultGet();
        
        if (ADCResult > 3000){
            led_SetHigh();
            header7_SetHigh();
        }
        if (ADCResult < 3000) {
            led_SetLow();
            header7_SetLow();
        }
        
        
        if (button_GetValue() == 1){
            __delay_ms(20);
            while (button_GetValue() == 1){
                header7_SetLow();
                led_SetLow();
            }
            __delay_ms(100);
        }
    }    
}
```
