# About laser tag

**Laser tag** is a **tactical combat simulation game**, which (despite it's name) uses **infrared LEDs**, just like a **TV remote**, to deliver hits.
Unlike **airsoft and paintball** which use **physical projectiles** that can **injure** players, **laser tag**, because it uses **IR LEDs**, is inherently **safe** and **not painful**, and therefore can be played without protective equipment (although it's advisable for both authentic military look and protecting yourself from falls and branches and other hazards).

While **airsoft and paintball** game events usually **restrict player ages** to **adults and teens** only (although **kids paintball markers** such as **JT Splatmaster** exist and are used by fields, **kids and teens/adults CANNOT play PAINTBALL together**), **laser tag** can be played by kids as **young as 5 years old (!!!)**; as well as **kids and adults CAN play LASER TAG together.**

## Myths about laser tag

### "Laser tag is just kids toys/amusement park rides"

**Laser tag** has a **very rich history** that dates back to development of **MILES** _(Multiple Integrated Laser Engagement System)_ - a system designed to **train soldiers on military exercises.**

**Commercial laser tag** began with **Photon** - an invention by **George Carter III.**

**Laser tag** can be played **not just on commercial arenas** but also in outdoor settings just like airsoft. 

**Laser tag electronics** can be **integrated** in **various body shells:** plastic toy blasters, cosplay replica props, airsoft guns, gelsoft guns, even deactivated firearms (!!!). Modern laser tag equipment also has realistic sound effects which can mimick real gunfire.

### "Laser tag doesn't deliver adrenaline because of no pain"

**Adrenaline** (aka **epinephrine**) is a **fight-or-flight hormone** that is released during a **risky situation**. While in airsoft or paintball, adrenaline release can be attributed to anticipation of getting hurt by a paintball or a BB, getting hit by an IR beam still provides a feedback that feels just like it's going to hurt you - without anything actually hurting you physically.

Laser tag sensors have LEDs and vibration motors that indicate being hit. The very sudden moment of hit indication can have the same effect as jumpscare screamers or other horror-like content. Even though 

### "You can cheat in laser tag"

**You can cheat in airsoft too.** **Airsoft cheating** is usually done by **not acknowledging yourself as hit** (rus. _маклауд/несознанщик_, jap. _ゾンビー_).

Generally, in **airsoft,** there's a **"one hit rule"** - namely, **if you've been hit by a BB once, you're dead.** **Continuing combat after being hit** by the BB is breaking the **"one hit rule"** and is considered as **cheating**.

**Laser tag**, however, allows **hit points** just like in video games. **If you're dead, your gun won't be able** to fire for the rest of the game.

Cheating in laser tag is usually done by **covering the sensors** with something to avoid getting hit, making yourself **invincible**. This is a **grave violation of laser tag rules** just like **not calling yourself as hit** when you're hit in **airsoft**.

This, however, can be prevented by a **sensor design**, where **sensors** are located **across the whole headband or vest**, not just on certain area.

***

## How laser tag guns work

### Circuitry

The **laser tag gun** has **two input buttons:** **fire trigger** and **reload**, and a fire selector switch. Reloading can be done not just by the button but also by cocking the bolt on some rifles.

![](https://github.com/hikayamasan353/LasertagArduino/blob/master/Fritzing/lasertag_all2_%D1%81%D1%85%D0%B5%D0%BC%D0%B0.png)

### Hit detection
Once the IR sensor receives a signal, it gets delivered directly to the gun. The gun decodes a signal data (player ID, team and damage) for processing, and sends a feedback signal to the sensors. If there are remaining hit points after receiving a hit, the feedback signal is 1 second vibration. If the player is killed, the feedback signal is 10 seconds duration.


