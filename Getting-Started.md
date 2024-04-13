# Getting Started

If you've just received a Remora1 and do not know what to do next - read on ...

## What's in the Box?

There are a couple of different parts to the Remora1. They are:

1. The Remora1 eCom.
1. The WiFi link, with it's adapter and cable. (optional)
1. A small crocodile clip. (optional)
1. A 3D printed board carrier. (optional)
1. A 3D printed case for the WiFi link. (optional)

## Power On

If you are already familiar with brushless motors and slot cars then the Remora1 is no different from what you already know - connect it and use it. It's that simple.

The Remora1 works out-of-the-box. [Solder a couple of wires](https://github.com/adrianblakey/slot-car-ecom/wiki/Soldering-Tips) on its input power pads and connect a motor to the output phase pads, and as the voltage rises above about 1.2V the motor will run.

### Connecting Lead Wires

If you position the power pads on the underside of the board facing down, the plus, positive pad is on the right hand side where you'll conventionally connect it to the guide. 

If by accident you connect the negative to positive and vice versa, the board will not run. You will NOT cause any damage to it, because it's protected.

### Connecting a Motor

Motors up to about 10,000Kv will work without any changes to the Remora1. However, when you first connect a motor, do not immediately apply full power. If a motor "cogs" or stutters when it starts, or this happens after its running - STOP IMMEDIATELY and increase the timing.

Before attaching motor phase wires you might want to use a couple of leads with crocodile clips on each end to rig the wires to the pads to ensure the motor rotates in the correct direction.

There is a fifty/fifty chance that you'll connect the motor so that it spins in the desired anti-clockwise direction, to move the car forward. If it runs the opposite direction [change its direction](https://github.com/adrianblakey/slot-car-ecom/wiki/Changing-The-Motor-Direction). 

Instead of soldering wires to the power pads you could use connectors. If you choose to do this, make sure the connectors you choose have appropriate mechanical and electrical properties. Note: the board itself is capable of carrying up to 18V, and current of 18amps - for a short duration. Slot car motors are also capable of drawing a lot of current ... You'll notice that the motor phase soldering pads are drilled to accept connectors to help you if you'd like to use them.

Soldering is a better solution because it's electrically and mechanically sound. And in an accident there is (if you've doe it right) less chance of a connector coming loose.

If your motor "cogs" it might very easily draw very high current