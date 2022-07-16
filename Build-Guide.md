Here is a step-by-step guide on how I built my Pico Quiz Box. This is not a one-size-fits-all guide, but the basics will remain the same for nearly every variation that can be created. 

# Step 1: Gather your Components & Materials
Check out the **Shopping List page** to see a full list of the components you will need to get started.

### Tools
* Flat Head Screw Diver (Small)
* Soldering Iron
* Solder
* Drill
* Utility Knife/Rotary Cutter/Dremel
* 12mm Spade Bit
* 5mm Drill Bit
* RJ45 Punch down Tool
* Wire strippers

### Components
* Raspberry Pi Pico (Or variant)
* Hookup Wires
* LEDs
* Momentary Switches (Push buttons)
* 12-Port Keystone Plate
* RJ45 Punch down Keystone Jack Insert
* RJ45 Connector
* Cat5e Cable
* Breadboard or Terminal Block Breakout Module Board
* USB Battery Pack
* Container/Box

# Step 2: Prep your Container Box


# Step 3: Assemble RJ45 Keystone and Jacks

**1. Layout your tools and components.**

You will need: 12 RJ45 Punch down Keystone Jack Inserts, 1 12-Port Keystone Plate, punch down tool, hookup wire, and a screwdriver depending on the style of keystone plate you purchased. 

**2. Assemble RJ45 Jacks**

Using your punch down tool, connect two wires from your hookup wire kit to the solid orange and the striped white and orange pins on the RJ45 Keystone Jacks. The solid orange wire on each jack will connect to a unique location your Raspberry Pi Pico later in this tutorial. The striped wire will also connect to the Pico, but will all end up in the same location. I recommend using 1 single wire that snakes between the jacks if possible. Otherwise, make sure all the striped wires meet at some point.
 
CableMatters has a great tutorial on how to wire a keystone jack.
https://www.cablematters.com/blog/Networking/how-to-wire-a-keystone-jack

![image](https://user-images.githubusercontent.com/73137019/179371130-aa5181ec-5e62-41c9-96b5-e804ce210d9c.png)

_Source: https://www.cablematters.com/blog/Networking/how-to-wire-a-keystone-jack_

**IMPORTANT: Always assemble the RJ45 jacks in the exact same way! This ensures interoperability between your systems. There are two standards for RJ45 termination. TIA/EIA 568A or 568B. For this design, the T568B pinout was chosen.**
![image](https://user-images.githubusercontent.com/73137019/179371136-0ad830d4-fc52-4f9b-ac7b-2f0def04f312.png)

_Source: https://www.cablematters.com/blog/Networking/how-to-wire-a-keystone-jack_

> This is the first major point where your system can look different than the all-in-one design used in this tutorial. For example, you could choose to have axillary boxes for each team which then lead into the main Pico Quiz Box, or you could choose a system that forgoes the RJ45 system and instead utilizes a smaller wire count with a minimum of two wires.

**3. Assemble your Keystone Plate**

Insert all 12 wired keystones into the keystone plate. You can find a tutorial on how to do this at https://infinity-cable-products.com/blogs/diy/attach-keystone-jack-to-wall-plate 

**Keep track of which wire goes to the solid orange pin and which goes to striped orange and white pin. You will also want a way to track which wire goes to which jack.**


# Step 4: Solder in the LEDs