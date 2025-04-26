# How laser tag guns work

Basically, a **laser tag gun** works just like a **TV remote**: it uses **infrared signals** to **deliver hits**, and relies on **sensors** to **register hits**.

A laser tag gun has these controls:
* Fire trigger - Self explanatory. 
* Reload button/pin - If the ammo (which is just virtual numbers - no physical stuff here!) in the magazine is zero, you have to press it to reload.
* Fire selector - Either classic 2 position (semi/auto), or we might think about implementing 3 position (semi/burst/auto) one - that was my original goal in fact by the way!

Each of these controls have input pins.

But this alone won't make the gun functional. We need to select the pins for IR emitter (IRsend) and IR receiver (IRrecv).
IR emitter is basically an IR LED that blinks modulated fast signals to deliver the information - just like the TV remote. However, unlike the TV remote which has wide beam and can be received sideways, in laser tag guns, IR light is straightforward and collimated like in a directional spotlight or a torch (yes, a laser tag gun is essentially an IR torch meeting an IR remote). 
Contrary to the name, laser tag uses regular LEDs and not real stimulated emission (laser) diodes. However, the lens is supposed to produced a straighforward collimated coherent IR beam from an LED just like a laser.

IR receiver is necessary and fundamental for hit detection. Without it, it's just a gun shaped TV remote and a cheating device (like in airsoft when you don't call hits). It also won't be able to be activated with a controller.

## Circuitry

The **laser tag gun** has **two input buttons:** **fire trigger** and **reload**, and a fire selector switch. Reloading can be done not just by the button but also by cocking the bolt on some rifles.

![](https://github.com/hikayamasan353/LasertagArduino/blob/master/Fritzing/lasertag_all2_%D1%81%D1%85%D0%B5%D0%BC%D0%B0.png)

## Hit detection
Once the IR sensor receives a signal, it gets delivered directly to the gun. The gun decodes a signal data (player ID, team and damage) for processing, and sends a feedback signal to the sensors. If there are remaining hit points after receiving a hit, the feedback signal is 1 second vibration. If the player is killed, the feedback signal is 10 seconds duration. If it's a message packet and not a fire packet, it executes the actions that are supposed to be done by the reception of the signal.


