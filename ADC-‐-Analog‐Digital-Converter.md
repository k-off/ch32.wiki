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

Channel 8 is used to measure the internal reference voltage, which is typically around 1.2V1. It can be used to calculate the actual VCC voltage of the microcontroller.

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
|CTLR2|0x50| Control Register 3* |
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

**SAMPTR2 Offset:** 0x10

**Access:** Read/Write

**Function:** Configure sampling time for each channel

## IOFRx (Injected Channel Data Offset Registers)

**Offset:** 0x14, 0x18, 0x1C, 0x20

**Access:** Read/Write

**Function:** Offset values for injected channels

## WDHTR/WDLTR (Watchdog High/Low Threshold)

**WDHTR Offset:** 0x24

**WDLTR Offset:** 0x28

**Access:** Read/Write

**Function:** Define analog watchdog thresholds

## RSQRx (Regular Sequence Registers)

**Offset:** 0x2C-0x34

**Access:** Read/Write

**Function:** Define regular channel conversion sequence

## ISQR (Injected Sequence Register)

**Offset:** 0x38

**Access:** Read/Write

**Function:** Define injected channel conversion sequence

## IDATARx (Injected Data Registers)

**Offset:** 0x3C-0x48

**Access:** Read-only

**Function:** Store injected channel conversion results

## RDATAR (Regular Data Register)

**Offset:** 0x4C

**Access:** Read-only

**Function:** Stores regular channel conversion result

# Examples

