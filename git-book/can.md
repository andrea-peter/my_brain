# CAN

## CAN 2.0-A vs. CAN 2.0-B

* A: 11 bit CAN ID
* B: 18 bit CAN ID

### Frame types

* Data: Frame containing node data for transmission
* Remote: Frame requesting transmission of a specific identifier
* Error: Frame transmitted by any node detecting an error
* Overload: Frame to inject a delay between data or remote frame

## ISO-TP (ISO 15765-2)

Transport protocol on top of CAN

### Frame types

* SS: Single frame
* FF: First frame
* CF: Consecutive frame
* FC: Flow control

***

{% embed url="https://en.wikipedia.org/wiki/CAN_bus" %}

