Welcome to the servowinch wiki!

A useful servo winch (a winch that can be commanded to a specific position) using a cheap DC motor and some standard electronic components.

The servowinch uses a 12V DC gearmotor that I bought here: https://www.aliexpress.com/item/JOY-New-Genuine-37MM-Gearbox-motor-torque-DC-gearmotors-37JGP3429-10PCS-LOT/32693922924.html but other motors can be used.

The 3D model works by accurately modeling your motor, etc, and creates an enclosure to support the components and mount securely.  You can change the shaft diameter, motor, gear ratio, mounting height, etc. and the body will adjust accordingly.  It's not user-friendly but it's possible.

The shaft is 1/2" EMT conduit.

Uses a standard (dual) H-bridge driver.

The microcontroller is a ESP8266-based board: the D1 mini.  Other ESP8266 boards can probably be made to work.  Code for an Arduino Uno is also included.

The rotary encoder is optical and is made from 2 photointerruptors like this one: https://www.aliexpress.com/item/20PCS-Groove-photoelectric-switch-Photoelectric-interrupter-Groove-coupler-Photoelectric-eye-H206/32699365712.html but similar devices can be made to work.

