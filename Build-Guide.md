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
* RJ45 Punch-down Keystone Jack Insert
* RJ45 Connector
* Cat5e Cable
* Breadboard or Terminal Block Breakout Module Board
* USB Battery Pack
* Container/Box

# Step 2: Prep your Container Box
This step depends mainly on the box that you choose. To prep your box, you will need to cut a hole for the Quiz Master reset button, 13 holes for LEDs [12 for quizzers and 1 for the reset state], and a cutout for the keystone plate and housing and holes for the screws. 

The LEDs linked in the shopping list are 5mm and fit nicely when a 5mm drill bit is used. For the Quiz Master reset button, a 12mm spade bit fits the listed buttons. The key plate can be cut in a variety of ways. Using a Dremel, router, or rotary blade worked out nicely. You may also want to drill a hole to allow a charging cable to pass through the box. This size should vary based on your cord. 

You will also want to determine where you will place the Raspberry Pi Pico so that you can determine how long you will need to cut some of the wirings.

# Step 3: Assemble RJ45 Keystone and Jacks

**1. Layout your tools and components.**

You will need: 12 RJ45 Punch-down Keystone Jack Inserts, 1 12-Port Keystone Plate, a punch-down tool, hookup wire, and a screwdriver depending on the style of keystone plate you purchased. 

**2. Assemble RJ45 Jacks**

Using your punch-down tool, connect two wires from your hookup wire kit to the solid orange and the striped white and orange pins on the RJ45 Keystone Jacks. The solid orange wire on each jack will connect to a unique location of your Raspberry Pi Pico later in this tutorial. The striped wire will also connect to the Pico, but will all end up in the same location. I recommend using 1 single wire that snakes between the jacks if possible. Otherwise, make sure all the striped wires meet at some point. This wire(s) will connect to the 3v3 [Out] pin on the Raspberry Pi Pico so be sure to cut the wire long enough so it can reach without being pulled taut. 
 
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

**Keep track of which wire goes to the solid orange pin and which goes to the striped orange and white pin. You will also want a way to track which wire goes to which jack.**

# Step 4: Solder in the LEDs
Press fit the LEDs into the box if you have not done so already. You will notice that the "legs" on the LEDs are two different sizes. A short leg and a long leg. Facing the LEDs in the same direction based on the legs will be helpful. 

Using a single strand of wiring, solder each of the short legs together. This wire will connect to a ground pin on the Raspberry Pi Pico so be sure to cut the wire long enough so it can reach without being pulled taut. 

Using a separate wire for each LED, on the long leg, solder on a wire long enough so it can reach without being pulled taut. These wires will be connected to unique pins on the Raspberry Pi Pico. 

**_Once all of your LEDs have been soldered into place and the keystone plate is assembled, attach the keystone plate to the box._**

# Step 5: Connect to the Pico

Using the diagram below, make the following connections. These connections can be made by soldering the lead directly to the Raspberry Pi Pico pins or by using a Terminal Block Breakout Module Board.

**Red Team**
* Button 1: GPIO #1
* Led 1: GPIO #13
* Button 2: GPIO #2
* Led 2: GPIO #14
* Button 3: GPIO #3
* Led 3: GPIO #15
* Button 4: GPIO #4
* Led 4: GPIO #16

**White Team**
* Button 1: GPIO #5
* Led 1: GPIO #17
* Button 2: GPIO #6
* Led 2: GPIO #18
* Button 3: GPIO #7
* Led 3: GPIO #19
* Button 4: GPIO #8
* Led 4: GPIO #20

**Blue Team**
* Button 1: GPIO #9
* Led 1: GPIO #21
* Button 2: GPIO #10
* Led 2: GPIO #22
* Button 3: GPIO #11
* Led 3: GPIO #26
* Button 4: GPIO #12
* Led 4: GPIO #27

**Quiz Master**
* Quiz Master Reset Button: GPIO #0
* Quiz Master Indicator Light: GPIO #28

![](https://github.com/ZacharyTinker/Pico-Quiz-Box/blob/main/Pico_Quiz_Box_V1.02.png)

# Step 6: Install the Pico-Quiz-Box. 

**1. Download Files**

Download the files from GitHub (https://github.com/ZacharyTinker/Pico-Quiz-Box/archive/refs/heads/main.zip) or by going to https://github.com/ZacharyTinker/Pico-Quiz-Box and clicking on the green "Code" button then clicking "Download ZIP"

**2. Use Thonnny**

Using Thonny install the files for the Pico Quiz Box onto the Raspberry Pi.

# Step 7: Create Triggers/Buttons**
Creating the Handbuzzer/Triggers/Buttons for jumping is fairly straight forward. 

**1. Cut Cat5e cable in half**

This creates two cords that can be used to create two hand buzzers. 

**2. Solder on Momentary Switches**

Using the same wiring scheme as above, solder the momentary switch to the wires. 

![](https://m.media-amazon.com/images/I/611YH4YvLbL._AC_SX679_.jpg)

It does not matter which wire goes to which solder point on the switch. Was is important is being consistent.


# Step 8: Final Assembly
With all of the steps completed above, you are now ready to finish assembling the Pico Quiz Box! 

**1. Attach the Raspberry Pico**
Secure the Raspberry Pi Pico to the box using any method of your choosing. If using a breadboard, there is often an adhesive backing that could be using to secure the Pico. There are also 4 mounting screw holes on the Pico. If using the screw holes, be sure to not over-tighten the Pico to the box. Doing so could bend the board and potentially damage it. 

**2. Attach the Battery Pack**
Secure the battery pack to the box using any method of your choosing such as double-sided tape or adhesive. For easy swapping, an adhesive-backed velcro is a great option. Plug the battery pack into the Raspberry Pi Pico. 

**3. Test the System**
Before closing up the box, be sure to test your system. With all of the solder points made, the battery pack charged and plugged into the Pico, and the files loaded you should be able to test your system using  