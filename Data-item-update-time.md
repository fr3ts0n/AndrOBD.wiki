# Data item cycle time

Per default AndrOBD cyclically requests all data items, which are supported by your vehicle.
The overall data update cycle time is directly dependent on the number of data items to be read.

This list of requested items to be updated can be limited by selecting (a set of) individual data items and display in a filtered list-, gauge-, head up-, dashboard- or graph display.

## OBD communication delay factors

AndrOBD attempts to read the signals at the highest possible rate considering the communication delay factors below. It does not use any additional delays or fixed update rates.

These communication delay factors are:

- ELM adapter response time / timeout
  - There is quite a big variance in response time between different ELM adapters / clones.
- Communication supported by vehicle
  - Method (CAN / K-Line)
  - Protocol (ISO / KWP / J1939)
  - Baud rate (10.4 - 500 kBaud)
- Protocol response time of the vehicle

## Adaptive timing feature

The adaptive timing function tries to optimize the adapter response time on protocol requests.
Details of the ELM internal functionality are described in [ELM327 manual](https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf).

Options for this function can be selected in AndrOBD settings.

Following options are available for selection:

- OFF - NO adaptive timing used
- ELM_AT1 - ELM adapter method 1 (adapter default setting)
- ELM_AT2 - ELM adapter method 2 (more aggressive optimization)
- SOFTWARE - AndrOBD software method
  - Minimum timeout limit [ms]

Since some older ELM models do not support the adapter methods, the AndrOBD software method provides a software adaption of the ELM read timeout to the smallest possible value during communication.
So communication starts rather slow and speeds up as long as the car reports valid data.
The algorithm learns the fastest possible response rate when it starts to receive NODATA responses.

Depending on the combination of your adapter, vehicle and OBD protocol it might be worth to play with these settings to receive best data response times.
