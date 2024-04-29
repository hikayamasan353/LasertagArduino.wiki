# How laser tag guns work

Basically, a **laser tag gun** works just like a **TV remote**: it uses **infrared signals** to **deliver hits**, and relies on **sensors** to **register hits**. 

## Circuitry

The **laser tag gun** has **two input buttons:** **fire trigger** and **reload**, and a fire selector switch. Reloading can be done not just by the button but also by cocking the bolt on some rifles.

![](https://github.com/hikayamasan353/LasertagArduino/blob/master/Fritzing/lasertag_all2_%D1%81%D1%85%D0%B5%D0%BC%D0%B0.png)

## Hit detection
Once the IR sensor receives a signal, it gets delivered directly to the gun. The gun decodes a signal data (player ID, team and damage) for processing, and sends a feedback signal to the sensors. If there are remaining hit points after receiving a hit, the feedback signal is 1 second vibration. If the player is killed, the feedback signal is 10 seconds duration.


