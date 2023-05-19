## power it up
For DC power input, 7~9V is good for both the shield and Metro.
I use two 18650 batteries in series as the power supply. It could
be connected through the jack on Metro or the power terminal on
the shield. Either way will work.

## wiring
![](https://github.com/superfatbird/xiaomotors/blob/main/media/wiring-1.png)
The DYNAMIXEL Shield was created for arduino. 
It may NOT be a good idea to just stack the shield on top of the metro.
The logic level of the shield is 5V. The TTL and RS485
communication circuit offered by the shield are pulled-up
to 5v. The 5V logic could be too much for the Metro M4 which
runs at 3.3V.

The operation/power voltage of the shield is motor depended.
The shield and the controller ( here is the metro) can share
the VIN pin. Power from the Jack on Metro or from the 
power terminal of the shield are connected together if
the jumper short circuit of VIN on the shield is inserted.

The 5v on the shield should be connected (supplied), otherwise
chip on the shield will draw current from the data connection
and drag the UART voltage from 3.3 to 1.6v.Communication fails
in such case.

Metro M4 features the ATSAMD51, the M4 MCU has single-wired
half-duplex USART mode. There may be a way to use this feature
to communicate with DYNAMIXEL motor directly without any extra
circuit like SN74HC126.

