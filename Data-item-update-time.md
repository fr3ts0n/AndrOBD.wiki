# Data item cycle time
Per default AndrOBD requests all data items, which are supported by your vehicle cyclically.
The overall data update cycle time is directly dependent on the number of data items to be read. 

This list of requested items to be updated can be limited by selecting (a set of) individual data items and display in a filtered list-, gauge-, head up-, dashboard- or graph display. 

# OBD communication delay factors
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
For the ELM adapter timeout AndrOBD provides a feature "Adaptive timing" which adapts the ELM read timeout to the smallest possible value during communication. So communication starts rather slow and speeds up as long as the car is reporting valid data. This feature can be en-/disabled in the OBD settings.
