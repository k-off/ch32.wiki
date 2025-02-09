GPIO (General Purpose Input/Output) is a feature available on most modern microcontrollers (MCUs) that provides easy access to the device's internal properties. GPIO pins are uncommitted digital signal pins on an integrated circuit or electronic circuit board that can be used as either an input or an output, or both, and are controllable by software.

An MCU can have several GPIO ports (A .. H) each containing up to 24 pins (up to 8 pins for CH32V003).
Each GPIO has a couple of registers associated with it:

**Configuration Registers**
|Name|Description|
|-|-|
|CFGLR|Configuration Register Low (pins 0-7)|
|CFGHR|Configuration Register High (pins 8-15)|


**Data Registers**
|Name|Description|
|-|-|
|INDR|Input Data Register|
|OUTDR|Output Data Register|
|BSHR|Bit Set/Reset Register|
|BCR |Bit Clear Register|
|LCKR|Configuration Lock Register|

# Registers

All registers of a GPIO are 32bit wide. Some of the bits might be reserved.

## CFGLR / CFGHR

**CFGLR** is used to configure **pins 0-7**. Offset from GPIO base address 0x00.

Each pin has 4 bits available for it's configuration: **CFGx** and **MODx** - 2 bits each

|Purpose|CFG7|MOD7|CFG6|MOD6|CFG5|MOD5|CFG4|MOD4|CFG3|MOD3|CFG2|MOD2|CFG1|MOD1|CFG0|MOD0|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|Bit index |31-30|29-28|27-26|25-24|23-22|21-20|19-18|17-16|15-14|13-12|11-10|9-8|7-6|5-4|3-2|1-0|

**CFGHR** is used to configure **pins 8-15** (not available for CH32V003). Offset from GPIO base address 0x04.

|Purpose|CFG15|MOD15|CFG14|MOD14|CFG13|MOD13|CFG12|MOD12|CFG11|MOD11|CFG10|MOD10|CFG9|MOD9|CFG8|MOD8|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|Bit index |31-30|29-28|27-26|25-24|23-22|21-20|19-18|17-16|15-14|13-12|11-10|9-8|7-6|5-4|3-2|1-0|

**CFG values**
|HEX|Bit1|Bit0|Description if MOD == 0|Description if MOD > 0|
|-|-|-|-|-|
|0x0|0|0|Analog input           |Push-Pull output|
|0x1|0|1|Floating input         |Open-drain output|
|0x2|1|0|Pull-up/Pull-down input|Push-Pull alt. function output|
|0x3|1|1|Reserved               |Open-drain alt. function output|

**MOD values**
|HEX|Bit1|Bit0|Description|
|-|-|-|-|
|0x0|0|0|Input mode|
|0x1|0|1|Output <10MHz|
|0x2|1|0|Output <20MHz|
|0x3|1|1|Output <30MHz|

## INDR

Input data register contains values for each of available pins (8 to 24 depending on on MCU). Read-only data. Offset from GPIO base address 0x08.

|Bit|31|30|29|28|27|26|25|24|...|7|6|5|4|3|2|1|0|
|  -|- |- |- |- |- |- |- |- |-  |-|-|-|-|-|-|-|-|
|Pin|* |* |* |* |* |* |* |* |...|7|6|5|4|3|2|1|0|

## OUTDR

Output data register contains values for each of available pins (8 to 24 depending on on MCU). Read/Write data. Offset from GPIO base address 0x0C.

|Bit|31|30|29|28|27|26|25|24|...|7|6|5|4|3|2|1|0|
|  -|- |- |- |- |- |- |- |- |-  |-|-|-|-|-|-|-|-|
|Pin|* |* |* |* |* |* |* |* |...|7|6|5|4|3|2|1|0|

## BSHR

Bit set-reset register. Write `1` to bits 16-31 to reset (value 0) pins 1-15. Write `1` to bits 0-15 to set (value 1) pins 1-15. Write-only. Number of pins depends on MCU. Offset from GPIO base address 0x10.

|Bit|31|...|16|<-Reset bits|Set bits->|15|...|0|
|  -|- |-  |- |-           |-         |- |  -|-|
|Pin|15|...|0 |<-Reset pins|Set pins->|15|...|0|



| | | | | | | | | | | | | | | | |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| | | | | | | | | | | | | | | | |
