The An2CAN is a small board designed to perform analog-to-digital conversion with direct forwarding to a CAN bus.

The concept of the An2CAN came about due to the necessity of adding multiple strain gauges on the suspension arms to measure the forces acting on them.
It has been designed to be as general purpose as possible, so that it can be also used to acquire other analog signals, such as APPS, BPPS, suspension springs travel, etc...

| Front | Back |
| --- | --- |
| ![image](https://github.com/eagletrt/an2can/assets/64556568/d1553bef-73c3-4070-849f-5fb367792f05) | ![image](https://github.com/eagletrt/an2can/assets/64556568/581ea28b-9a20-45b3-a8ef-e83cdfb8f5d9) |

It has the following features:
* 4x input stages, each with either:
  * 1x strain gauge ADC with quarter or half wheatstone bridge with optional offset
  * 2x general purpose single-ended ADC
  * 1x general purpose differential ADC
* every stage has a separate and configurable:
  * gain
  * input voltage divider
  * input pull-up or pull-down
  * first order filtering
* ambient temperature sensing
* 4-bit addressing to allow for a sharing a single firmware between multiple different boards
* USB-C connection for both power and data (if CAN is not used)
* 1x CAN bus connection (if USB data is not used)
* 1x I2C connection with pull-ups
* 1x SPI connection
* 1x user LED