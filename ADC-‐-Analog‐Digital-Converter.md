# General info

The Analog-to-Digital Converter (ADC) in the CH32 microcontroller series plays a crucial role in interfacing the microcontroller with the analog world. It converts analog signals, such as those from sensors, into digital values that the microcontroller can process. Maximum measured voltage of ADC must be not higher than supply voltage of the MCU, ie 3.3V or 5V.

**Applications:**
 - Sensor data acquisition (temperature, pressure, light)
 - Signal processing
 - Monitoring battery voltage levels
 - Control systems requiring analog feedback

**Conversion Process.** The ADC samples an analog input voltage and converts it into a digital representation. This process typically involves successive approximation or other methods to achieve the desired resolution.

**Input Channels.** The ADC in CH32 microcontrollers supports multiple input channels, allowing it to sample different sources. For example, the CH32V003 model features up to **8 external** channels and **2 internal channels for sampling**.

**Resolution.** The ADCs in these microcontrollers generally offer **10-bit or 12-bit resolution**, meaning they can represent input voltages as digital **values ranging from 0 to 1023(4095)**.

## Channels and pins

ADC channels are typically connected to specific pins on microcontrollers, and this mapping is not arbitrary. The connection between ADC channels and pins is determined by the hardware design of the microcontroller.

CH32V003 channel to pin mapping:
|Channel|Pin|Remarks|
|-|-|-|
|0|PA2|External, *), **), ***)|
|1|PA1|External, *), **), ***)|
|2|PC4|External, *), **), ***)|
|3|PD2|External, *), **), ***)|
|4|PD3|External, *), **), ***)|
|5|PD5|External, *), **), ***)|
|6|PD6|External, *), **), ***)|
|7|PD4|External, *), **), ***)|
|8|-|Internal voltage reference |
|9|-|Internal temperature sensor|

* May not be usable if external crystal is connected

** The exact availability of pins may vary depending on the specific package of the CH32V003 being used (e.g., TSSOP20, QFN20, SOP16, SOP8)

*** When using these ADC channels, the corresponding pins need to be configured for analog input mode in software before performing ADC conversions

Channel 8 is used to measure the internal reference voltage, which is typically around 1.2V. It can be used to calculate the actual VCC voltage of the microcontroller.

Channel 9 is connected to the chip's internal temperature sensor. It allows for measuring the chip's internal temperature.

## Conversion types

Injected and regular conversions refer to two different modes of operation for the Analog-to-Digital Converter (ADC). These modes dictate how the ADC samples input signals and how they prioritize conversions.

**Injected conversion** refers to a high-priority ADC conversion that can interrupt ongoing regular conversions. This mode allows specific channels to be sampled immediately when a trigger occurs, regardless of what the ADC is currently processing. Injected channels are designed for scenarios where timely data acquisition is critical, such as capturing transient signals or responding to external events.

**Regular conversion** involves a sequence of channels that the ADC samples regularly based on a predefined schedule. These conversions occur in a continuous loop or sequence without interruption from injected conversions unless an injected trigger occurs. Regular channels are typically used for standard data acquisition tasks where timing is less critical compared to injected conversions.

## Conversion triggers

The ADC can be triggered by various sources, including timers and external signals, allowing for flexible operation based on application needs.

External triggers for the ADC  allow for precise control over when ADC conversions are initiated. Each trigger source corresponds to a specific event or signal that can be used to start the conversion process.

### Regular conversion triggers

|Trigger|Description|
|-|-|
|ADC_ExternalTrigConv_T1_TRGO|This trigger is linked to the **Timer 1 (T1) Trigger Output (TRGO)**. When Timer 1 reaches a specific event (like overflow or match), it generates a pulse that can be used to start an ADC conversion. This is useful for synchronizing ADC readings with timer events, such as measuring signals at regular intervals.|
|ADC_ExternalTrigConv_T1_CC1|This trigger is associated with the Capture/Compare channel 1 **(CC1) of Timer 1**. When a specific condition is met in this channel (like a compare match), it generates a signal that triggers the ADC conversion. This allows for precise timing of conversions based on specific events in Timer 1, making it suitable for applications requiring high accuracy.|
|ADC_ExternalTrigConv_T1_CC2|Similar to CC1, this trigger is linked to Capture/Compare channel 2 **(CC2) of Timer 1**.|
|ADC_ExternalTrigConv_T2_TRGO|This trigger operates similarly to T1_TRGO but is associated with **Timer 2 (T2) Trigger Output (TRGO)**.|
|ADC_ExternalTrigConv_T2_CC1|This trigger uses Capture/**Compare channel 1 of Timer 2** to initiate ADC conversions.|
|ADC_ExternalTrigConv_T2_CC2|This trigger is associated with Capture/**Compare channel 2 of Timer 2**. |
|ADC_ExternalTrigConv_Ext_PD3_PC2|This trigger utilizes an **external signal connected to pin PD3 or PC2**. It allows the ADC to start conversions based on external events, such as signals from sensors or other peripherals, making it highly versatile for various applications where external input is required.|
|ADC_ExternalTrigConv_None|This option indicates that **no external triggering will be used** for initiating ADC conversions. Instead, conversions **can be started through software commands** or other internal mechanisms. This mode is useful when precise timing based on external events is not necessary.|

### Injecrted conversion triggers

|Trigger|Description|
|-|-|
|ADC_ExternalTrigInjecConv_T1_CC3|This trigger is associated with Capture/Compare channel 3 **(CC3) of Timer 1**. When a specific event occurs in this channel (like a compare match), it generates a signal that initiates the conversion of an injected ADC channel. This is useful for applications requiring immediate response to specific timer events, allowing for precise timing in data acquisition.|
|ADC_ExternalTrigInjecConv_T1_CC4|Similar to CC3, but linked linked to Capture/Compare channel 4 **(CC4) of Timer 1**.|
|ADC_ExternalTrigInjecConv_T2_CC3|Trigger associated with Capture/Compare channel 3 **(CC3) of Timer 2**.|
|ADC_ExternalTrigInjecConv_T2_CC4|Trigger associated with Capture/Compare channel 4 **(CC4) of Timer 2**.|
|ADC_ExternalTrigInjecConv_Ext_PD1_PA2|This trigger utilizes an external signal **connected to pin PD1 or PA2**. It allows the ADC to start injected conversions based on external events, such as signals from sensors or other peripherals. This feature is particularly useful in applications where external inputs dictate when measurements should occur.|
|ADC_ExternalTrigInjecConv_None|This option indicates that **no external triggering** will be used for initiating injected ADC conversions. Instead, **conversions can be started through software commands** or other internal mechanisms. This mode is suitable for scenarios where immediate response to external events is not required.|

## Clock
The ADC Clock is the frequency at which the ADC operates, determining how quickly it can perform conversions. The clock frequency influences both the sampling time and total conversion time. **This clock is derived from the APB2 clock (PCLK2).**

**Clock Frequency.** The ADC clock frequency can vary based on system settings and configurations, often set by dividing a higher system clock frequency. For instance, if the system clock is 48 MHz and configured with a prescaler, the ADC clock might be set to a lower frequency (e.g., 12 MHz).

**Conversion Timing.** The total conversion time for an ADC includes both sampling time and conversion time, which is also defined in clock cycles. For example, if an ADC requires 12 cycles for conversion and 3 cycles for sampling, at a clock frequency of 12 MHz, this would result in a total conversion time that can be calculated based on these parameters.

**Impact on Sampling Rate.** The maximum achievable sampling rate is directly related to the ADC clock speed and how many cycles are allocated for sampling and conversion. A higher ADC clock allows for faster conversions but may require careful management of sampling times to ensure accuracy.

**To set up ADC** clock one could use the following: `RCC_ADCCLKConfig(uint32_t RCC_PCLK2);`.

|Predefined clock divider|Resulting clock frequency|
|-|-|
|RCC_PCLK2_Div2|PCLK2/2|
|RCC_PCLK2_Div4|PCLK2/4|
|RCC_PCLK2_Div6|PCLK2/6|
|RCC_PCLK2_Div8|PCLK2/8|
|RCC_PCLK2_Div12|PCLK2/12|
|RCC_PCLK2_Div16|PCLK2/16|
|RCC_PCLK2_Div24|PCLK2/24|
|RCC_PCLK2_Div32|PCLK2/32|
|RCC_PCLK2_Div48|PCLK2/48|
|RCC_PCLK2_Div64|PCLK2/64|
|RCC_PCLK2_Div96|PCLK2/96|
|RCC_PCLK2_Div128|PCLK2/128|

## Sampling Time

ADC Sampling Time refers to the duration that the ADC allows its sample-and-hold capacitor to charge to the input voltage level before starting the conversion process. This time is crucial for ensuring that the ADC accurately captures the analog signal being measured.

**Measurement Duration.** The sampling time is typically defined in terms of clock cycles of the ADC clock. For example, settings like ADC_SampleTime_3Cycles or ADC_SampleTime_9Cycles specify how many clock cycles are allocated for sampling.

**Input Impedance Considerations.** The required sampling time can vary based on the impedance of the input signal. Higher impedance sources may require longer sampling times to allow the sample-and-hold capacitor to charge adequately.

**Trade-off Between Speed and Accuracy.** Shorter sampling times enable faster conversion rates but may lead to inaccuracies if the input signal does not stabilize quickly enough. Conversely, longer sampling times improve accuracy at the cost of reduced throughput.

|Predefined sampling time|Value|
|-|-|
|ADC_SampleTime_3Cycles|0u|
|ADC_SampleTime_9Cycles|1u|
|ADC_SampleTime_15Cycles|2u|
|ADC_SampleTime_30Cycles|3u|
|ADC_SampleTime_43Cycles|4u|
|ADC_SampleTime_57Cycles|5u|
|ADC_SampleTime_73Cycles|6u|
|ADC_SampleTime_241Cycles|7u|


# Registers

All registers of an ADC are 32bit wide. Some of the bits might be reserved.

An MCU can have several ADC's (1 .. x). Each ADC has a couple of registers associated with it:

**Configuration Registers**
|Name|Offset from base address|Description|
|-|-|-|
|CTLR1|0x04| Control Register 1 |
|CTLR2|0x08| Control Register 2 |
|CTLR3|0x50| Control Register 3* |
*not available on CH32V003


**Data Registers**
|Name|Offset from base address|Description|
|-|-|-|
|STATR|0x00|Status register|
|SAMPTR1,2|0x0C,0x10|Sample time registers|
|IOFR1,2,3,4|0x14,0x18, 0x1C, 0x20|Injected data offset registers|
|WDHTR|0x24|Watchdog high threshold register|
|WDLTR|0x28|Watchdog low threshold register|
|RSQR1/2/3|0x2C, 0x30, 0x34|Regular sequence registers|
|ISQR|0x38|Injected sequence register|
|IDATAR1/2/3/4|0x3C, 0x40, 0x44, 0x48|Injected data registers|
|RDATAR|0x4C|Regular data register|
|DLYR|0x50|Delayed data register (CH32V003 only)|
|WDTR1/2/3|0x54, 0x58, 0x5C|Watchdog threshold 1,2,3 registers (not available on CH32V003)|

## STATR (Status Register) 

**Offset:** 0x00

**Access:** Read/Write for clear bits

**Function:** Contains ADC status flags

Bits | Name | Description
-- | -- | --
0 | AWD | Analog watchdog flag. Set when converted voltage crosses thresholds
1 | EOC | End of conversion flag. Set when regular channel conversion complete
2 | JEOC | Injected channel end of conversion flag
3 | JSTRT | Injected channel start flag
4 | STRT | Regular channel start flag
5-31 | Reserved | Must be kept at reset value

## CTLR1 (Control Register 1)

**Offset:** 0x04

**Access:** Read/Write

**Function:** Primary ADC control settings

Bits | Name | Description
-- | -- | --
0 | AWDCH[4:0] | Analog watchdog channel select
5 | EOCIE | End of conversion interrupt enable
6 | AWDIE | Analog watchdog interrupt enable
7 | JEOCIE | Injected channel EOC interrupt enable
8 | SCAN | Scan mode enable
9-11 | AWDSGL | Enable watchdog on single/all channels
12 | JAUTO | Automatic Injected group conversion
13 | DISCEN | Discontinuous mode on regular channels
14 | JDISCEN | Discontinuous mode on injected channels
15-21 | RESERVED | Must be kept at reset value
22 | JAWDEN | Analog watchdog enable on injected channels
23 | AWDEN | Analog watchdog enable on regular channels
24-31 | Reserved | Must be kept at reset value

## CTLR2 (Control Register 2)

**Offset:** 0x08

**Access:** Read/Write

**Function:** Secondary ADC control settings

Bits | Name | Description
-- | -- | --
0 | ADON | ADC enable
1 | CONT | Continuous conversion mode
2 | CAL | Calibration
3-7 | Reserved | Must be kept at reset value
8 | DMA | DMA enable
9-11 | Reserved | Must be kept at reset value
12-14 | ALIGN | Data alignment
15-16 | JEXTSEL | External event select for injected group
17 | JEXTTRIG | External trigger enable for injected channels
18-19 | Reserved | Must be kept at reset value
20-22 | EXTSEL | External event select for regular group
23 | EXTTRIG | External trigger enable for regular channels
24-31 | Reserved | Must be kept at reset value

## SAMPTRx (Sample Time Registers)

**SAMPTR1 Offset:** 0x0C

Bits | Name | Description
-- | -- | --
0..2|SMP10| sample time configuration for channel 10
...|...|...
15..17|SMP15| sample time configuration for channel 15
18..31| NA | Reserved

**SAMPTR2 Offset:** 0x10

Bits | Name | Description
-- | -- | --
0..2|SMP0| sample time configuration for channel 0
...|...|...
27..29|SMP9| sample time configuration for channel 9
30..31| NA | Reserved

**Access:** Read/Write

**Function:** Configure sampling time for each channel

Sampling time settings
Value|Description
-|-
000|3 cycles
001|9 cycles
010|15 cycles
011|30 cycles
100|43 cycles
101|57 cycles
110|73 cycles
111|241 cycles

## IOFRx (Injected Channel Data Offset Registers)

**Offset:** 0x14, 0x18, 0x1C, 0x20

**Access:** Read/Write

**Function:** Offset values for injected channels

Bits | Name | Description
-- | -- | --
0..9|JOFFSETx| 1)
10..31|NA|Reserved

1): The data offset value of the injected channel x. When converting the injected channels, this value defines the value used to subtract from the original conversion data. The result of the conversion can be read out in the ADC_IDATARx register.

## WDHTR/WDLTR (Watchdog High/Low Threshold)

**WDHTR Offset:** 0x24

Bits | Name | Description
-- | -- | --
0..9|HT| High threshold
10..31|NA|Reserved

**WDLTR Offset:** 0x28

Bits | Name | Description
-- | -- | --
0..9|LT| Low threshold
10..31|NA|Reserved

**Access:** Read/Write

One can change the values of WDHTR and WDLTR during the conversion process, but they will take effect at the next conversion.

**Function:** Define analog watchdog thresholds

## RSQRx (Regular Sequence Registers)

**Offset:** 0x2C-0x34

**Access:** Read/Write

**Function:** Define regular channel conversion sequence

**RSQR1**
Bits | Name | Description
-- | -- | --
0..5|SQ13| Index of channel 13 in the conversion sequence
...|...|...
15..19|SQ15| Index of channel 15 in the conversion sequence
20..24|LA| Amount of channels in the conversion sequence
10..31|NA|Reserved

**RSQR2(3)**
Bits | Name | Description
-- | -- | --
0..5|SQ7(1)| Index of channel 7 (1 in reg. RSQR3) in the conversion sequence
...|...|...
25..29|SQ12(6)| Index of channel 12 (6 in reg. RSQR3) in the conversion sequence
30..31|NA|Reserved

**Max sequence length is 9.**

## ISQR (Injected Sequence Register)

**Offset:** 0x38

**Access:** Read/Write

**Function:** Define injected channel conversion sequence

Bits | Name | Description
-- | -- | --
0..5|SQ1| Index of injected channel 1 in the conversion sequence
...|...|...
15..19|SQ4| Index of injected channel 4 in the conversion sequence
20..21|LA| Amount of channels in the conversion sequence
10..31|NA|Reserved

**Max sequence length is 9.**

## IDATARx (Injected Data Registers)

**Offset:** 0x3C-0x48

**Access:** Read-only

**Function:** Store injected channel conversion results

## RDATAR (Regular Data Register)

**Offset:** 0x4C

**Access:** Read-only

**Function:** Stores regular channel conversion result

Bits | Name | Description
-- | -- | --
0..15|DATA| Data from conversion, left- or right-aligned
16..31|NA| Reserved

## IDATARx (Injected Data Register)

**Offset:** 0x3C, 0x40, 0x44, 0x48

**Access:** Read-only

**Function:** Stores regular channel conversion result

Bits | Name | Description
-- | -- | --
0..15|DATA| Data from conversion, left- or right-aligned
16..31|NA| Reserved

## DLYR (Delayed Data Register)

**CH32V003x only**

**Offset:** 0x4C

**Access:** R/W

**Function:** Data delay settings

Bits | Name | Description
-- | -- | --
0..9|DLYVLU| External trigger delay value in ADC clock cycles 0..1023
10|DLYSRC| External trigger source: 0 - regular channel, 1 - injected channel
11..31|NA| Reserved

# Examples

## Enable ADC with regular channels

```
// ADC initialization with regular channels
void ADC_Init_Regular(void) {
    // Enable ADC clock
    RCC->APB2PCENR |= RCC_APB2Periph_ADC1;
    
    // Reset ADC
    RCC->APB2PRSTR |= RCC_APB2Periph_ADC1;
    RCC->APB2PRSTR &= ~RCC_APB2Periph_ADC1;
    
    // Configure ADC clock divider
    RCC->CFGR0 &= ~(0x3F << 11);
    RCC->CFGR0 |= (0x6 << 11);  // ADC clock = APB2/8
    
    // Power up ADC
    ADC1->CTLR2 |= ADC_ADON;
    
    // Wait for stable power
    for(volatile uint16_t i = 0; i < 1000; i++);
    
    // Start calibration
    ADC1->CTLR2 |= ADC_CAL;
    while(ADC1->CTLR2 & ADC_CAL);
    
    // Configure for regular channels
    ADC1->SAMPTR2 = 0x0707;  // Set sampling time for channels 0-1
    ADC1->RSQR1 = 0x00000001;  // 2 conversions in regular sequence
    ADC1->RSQR3 = 0x00000010;  // CH1 first, CH0 second
}
```

## Setup timer as External Trigger

```
// Setup ADC with external trigger on TRGO
void ADC_ExtTrig_Setup(void) {
    // Configure external trigger source
    ADC1->CTLR2 &= ~ADC_EXTSEL;
    ADC1->CTLR2 |= (0x7 << 17);  // Select TRGO as trigger
    
    // Enable external trigger
    ADC1->CTLR2 |= ADC_EXTTRIG;
    
    // Enable Timer as trigger source
    TIM1->CR2 &= ~TIM_CR2_MMS;
    TIM1->CR2 |= TIM_TRGOSource_Update;
}
```

## Setup Analog Watchdog

```
// Configure analog watchdog
void ADC_Watchdog_Setup(void) {
    // Set watchdog thresholds
    ADC1->WDHTR = 0x0FFF;  // High threshold
    ADC1->WDLTR = 0x0000;  // Low threshold
    
    // Configure watchdog channel
    ADC1->CTLR1 &= ~ADC_AWDCH;
    ADC1->CTLR1 |= (0x01);  // Watch channel 1
    
    // Enable watchdog on single channel
    ADC1->CTLR1 |= ADC_AWDSGL;
    
    // Enable watchdog
    ADC1->CTLR1 |= ADC_AWDEN;
    
    // Enable watchdog interrupt
    ADC1->CTLR1 |= ADC_AWDIE;
    NVIC_EnableIRQ(ADC1_IRQn);
}
```

## Setup conversion modes

```
// Single mode, single channel
void ADC_Single_Mode(void) {
    ADC1->CTLR2 &= ~ADC_CONT;  // Disable continuous mode
    ADC1->RSQR1 = 0x00000000;  // One conversion
    ADC1->RSQR3 = 0x00000001;  // Channel 1
}

// Continuous mode
void ADC_Continuous_Mode(void) {
    ADC1->CTLR2 |= ADC_CONT;  // Enable continuous mode
    ADC1->RSQR1 = 0x00000003;  // Four conversions
    ADC1->RSQR3 = 0x03020100;  // Channels 0-3
}
```

## TIM1 triggers ADC, ADC changes PWM

```
// CH32V003 TIM1 PWM and ADC triggered conversion setup
#include "ch32v00x.h"

// Function prototypes
void GPIO_Configuration(void);
void TIM1_Configuration(void);
void ADC_Configuration(void);
void NVIC_Configuration(void);

// Global variables for ADC results
volatile uint16_t ADC_InjectedValue = 0;

int main(void) {
    // Initialize system clocks
    SystemInit();
    
    // Configure all peripherals
    GPIO_Configuration();
    TIM1_Configuration();
    ADC_Configuration();
    NVIC_Configuration();
    
    while(1) {
        // Main loop
    }
}

void GPIO_Configuration(void) {
    // Enable GPIOD peripheral clock
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOD, ENABLE);
    
    // Configure PD0 and PD2 as TIM1 PWM outputs (Push-pull, max speed 50MHz)
    GPIO_InitTypeDef GPIO_InitStructure;
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0 | GPIO_Pin_2;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOD, &GPIO_InitStructure);
    
    // Configure PD4 as analog input for ADC
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_4;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
    GPIO_Init(GPIOD, &GPIO_InitStructure);
}

void TIM1_Configuration(void) {
    // Enable TIM1 peripheral clock
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_TIM1, ENABLE);
    
    // Time base configuration
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
    TIM_TimeBaseStructure.TIM_Period = 999;          // 1000 steps for PWM
    TIM_TimeBaseStructure.TIM_Prescaler = 47;        // 48MHz/48 = 1MHz timer clock
    TIM_TimeBaseStructure.TIM_ClockDivision = 0;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
    TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM1, &TIM_TimeBaseStructure);
    
    // PWM configuration for Channel 1 (PD0)
    TIM_OCInitTypeDef TIM_OCInitStructure;
    TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM1;
    TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
    TIM_OCInitStructure.TIM_Pulse = 500;            // 50% duty cycle
    TIM_OCInitStructure.TIM_OCPolarity = TIM_OCPolarity_High;
    TIM_OC1Init(TIM1, &TIM_OCInitStructure);
    
    // PWM configuration for Channel 3 (PD2)
    TIM_OCInitStructure.TIM_Pulse = 250;            // 25% duty cycle
    TIM_OC3Init(TIM1, &TIM_OCInitStructure);
    
    // Configure CC3 as trigger output (TRGO)
    TIM_SelectOutputTrigger(TIM1, TIM_TRGOSource_OC3Ref);
    
    // Enable TIM1 interrupts for CC3
    TIM_ITConfig(TIM1, TIM_IT_CC3, ENABLE);
    
    // Enable TIM1 main output (required for advanced timers)
    TIM_CtrlPWMOutputs(TIM1, ENABLE);
    
    // Enable TIM1
    TIM_Cmd(TIM1, ENABLE);
}

void ADC_Configuration(void) {
    // Enable ADC peripheral clock
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);
    
    // Configure ADC clock (PCLK2/8)
    RCC_ADCCLKConfig(RCC_PCLK2_Div8);
    
    // ADC configuration
    ADC_InitTypeDef ADC_InitStructure;
    ADC_InitStructure.ADC_Mode = ADC_Mode_Independent;
    ADC_InitStructure.ADC_ScanConvMode = DISABLE;
    ADC_InitStructure.ADC_ContinuousConvMode = DISABLE;
    ADC_InitStructure.ADC_ExternalTrigConv = ADC_ExternalTrigInjecConv_T1_CC3;
    ADC_InitStructure.ADC_DataAlign = ADC_DataAlign_Right;
    ADC_InitStructure.ADC_NbrOfChannel = 1;
    ADC_Init(ADC1, &ADC_InitStructure);
    
    // Configure injected channel for PD4 (ADC Channel 4)
    ADC_InjectedChannelConfig(ADC1, ADC_Channel_4, 1, ADC_SampleTime_239Cycles5);
    
    // Enable ADC injected interrupts
    ADC_ITConfig(ADC1, ADC_IT_JEOC, ENABLE);
    
    // Enable external trigger for injected channels
    ADC_ExternalTrigInjectedConvCmd(ADC1, ENABLE);
    
    // Enable ADC
    ADC_Cmd(ADC1, ENABLE);
    
    // Calibrate ADC
    ADC_ResetCalibration(ADC1);
    while(ADC_GetResetCalibrationStatus(ADC1));
    ADC_StartCalibration(ADC1);
    while(ADC_GetCalibrationStatus(ADC1));
}

void NVIC_Configuration(void) {
    NVIC_InitTypeDef NVIC_InitStructure;
    
    // Configure TIM1 CC3 interrupt
    NVIC_InitStructure.NVIC_IRQChannel = TIM1_CC_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
    
    // Configure ADC interrupt
    NVIC_InitStructure.NVIC_IRQChannel = ADC1_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_Init(&NVIC_InitStructure);
}

// TIM1 CC interrupt handler
void TIM1_CC_IRQHandler(void) {
    if(TIM_GetITStatus(TIM1, TIM_IT_CC3) != RESET) {
        // Clear interrupt flag
        TIM_ClearITPendingBit(TIM1, TIM_IT_CC3);
        
        // Add any CC3 specific code here
    }
}

// ADC interrupt handler
void ADC1_IRQHandler(void) {
    if(ADC_GetITStatus(ADC1, ADC_IT_JEOC) != RESET) {
        // Read injected conversion result
        ADC_InjectedValue = ADC_GetInjectedConversionValue(ADC1, ADC_InjectedChannel_1);

        // Clear interrupt flag
        ADC_ClearITPendingBit(ADC1, ADC_IT_JEOC);
    }
}
```