---
Title: "Navion FC"
Author: "Oussama NAOUAR"
Description: "It is a small all-in-one flight controller used for autonomous vehicles. It will run Ardupilot and is compatible with any type of autonomous vehicles."
Created at: "2026-05-27"
---

# Entry 1
- ID: 9503
- Author: Oussama NAOUAR
- Created At: 2026-05-27T01:23:32Z

## Content

**26-05-2026**

Today, I started making the schematics of my flight computer.
It will feature :
- 8 ESC Outputs
- a PPM/SBUS input
- Barometer
- GPS+Magnetometer header
- SWD header
- Battery voltage measurement
- Telemetry header
- USB-C connector
- Internal IMU
- Neopixel headers

Today, I took care of the USB-C connector, battery voltage measuring circuit, the remote receiver PPM and SBUS input, the barometer, and the 8 ESC inputs.

I also made the reset button for the MCU, but I will continue working on the MCU part later.

I took a lot of inspiration from the [Merlyn411 FlightController project](https://github.com/YeetTheAnson/Merlyn411-FlightController/tree/main/PCB) and tried following its schematic in the difficult parts that I couldn't really understand, like the USB-C connector.

<img width="3507" height="2480" alt="image (2)" src="https://github.com/user-attachments/assets/98868d39-a25e-40b3-b2b9-a57887b95eb6" />

**Total time spent: 2.11 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/BXDrrRpA9SfZ/timelapse-BXDrrRpA9SfZ.mp4
- https://public.lapse-hackclub.link/timelapses/B9W0d7Ic9RaP/timelapse-B9W0d7Ic9RaP.mp4

# Entry 2
- ID: 10053
- Author: Oussama NAOUAR
- Created At: 2026-05-29T03:26:53Z

## Content

**28-05-2026**

Today I made a lot of progress in making the schematic.

I added the MPU6500 IMU and a 16MB external flash memory.

But when adding the flash memory, I did some research on why I need it, and found that Ardupilot requires at least 1MB of flash memory for the microcontroller to run the full Ardupilot firmware.

The issue is that the MCU I used in the first place (STM32F411CEU6) only has 512KB. Furthermore, the GPIO pins are getting crowded and it was becoming difficult to find empty pins that had specific features (Timers, I²C, SPI, SDMMC...)

So I changed the MCU for the STM32H743VIT6.

Since I changed the MCU, I had to check the new pinout to wire all of the components.

So I opened the datasheet for both MCU models and kept comparing specific pins' features.

Luckily most of the features shared the same pins across the 2 MCU variants.

After that, I added a MicroSD card reader.

Then was time for the GPS+Compass and telemetry headers, and this is where everything got confusing.

Since I don't have control over the modules' pinouts and that they come in a lot of different versions, it wasn't easy to determine how the headers should be connected inside my PCB.

Finding pinouts for the GPS+Compass module was very difficult and confusing since they came with 4 different generations of connectors, each compatible with a set of Pixhawk and APM models. And a lot of datasheets and pinouts were very confusing since TX and RX should be connected crosswise, and most of the ressources I found put them in the same location, meaning a parallel connection.

And after deciding to use the new 10-pin connector that's available on the HOLYBRO M9N and M10 GPS+Compass modules, apparently the safety features' pins and the buzzer pin need special connections on the PCB side, and I'm not really convinced since I did not find ressources regarding this. And to make things even better, the V2 of these modules don't feature the buzzer and safety features, but aren't sold anywhere. I couldn't understand anything.

So I decided to skip that for now and deep diver in this topic later.

I then proceeded by making the USART header for the telemetry. 

I then had to re-do the ESC outputs, PPM/SBUS input, and battery voltage input wiring.

I left these to the very end since they did not require very special pins, meaning that I can wire them after assigning all of the special pins to the other components. They needed timer pins but I thought that they were available across a lot of pins. But I was partially wrong. I struggled a lot to find empty timer pins, preferably connected to the same timer, or split between 2 timers. 

In the end I went with TIM1 for ESC1-4, and TIM4 for ESC5-8. TIM1 is the most capable and well-suited for driving ESCs, so the first 4 outputs will be the main ones used.

I also had to re-wire the barometer I2C pins, and found that I forgot to wire 2 other pins.

And finally, I checked for missing connections and marked all of the N.C. pins with a "X" to eliminate any doubt when looking at them in the future.

**P.S. :** I also fixed some symbols while going through the schematic to avoid confusion when routing the PCB later.

<img width="4960" height="3507" alt="image" src="https://github.com/user-attachments/assets/109a2cc6-ffd5-4357-b535-e819e3ab0670" />

**Total time spent: 5.68 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/sB3TUtUbuKgO/timelapse-sB3TUtUbuKgO.mp4
- https://public.lapse-hackclub.link/timelapses/-a7-ZCGvXQuL/timelapse--a7-ZCGvXQuL.mp4

# Entry 3
- ID: 10319
- Author: Oussama NAOUAR
- Created At: 2026-05-30T04:51:11Z

## Content

**29-05-2026**

I can say that the schematic is ready and that I can start routing soon.

Today, I spent a lot of time researching.
I started by digging deeper into the GPS connector issue, and decided to go with the old Molex connectors to use cheaper GPS modules like the Radiolink SE100.

So I made the GPS and magnetometer headers for that one using the official pinout provided by Radiolink.

Other than that, I added :
- Passive buzzer to play some melodies and chimes
- A safety switch header
- A power LED
- A boot selection button for the MCU
- The 2 crystals the MCU needs to regulate internal clock speeds
- 4 headers for neopixels
- 5V buck converter
- A 3.3V linear voltage regulator
- Connected the MCU to power with the needed decoupling capacitors
- Added filtering capacitors to the power lines

I kept assigning the footprints of every component in real time and check it in the PCB editor. It will make it quicker to start routing the PCB.

I had to fix some symbols in the process.

When choosing the accessory connectors, I did some research on connector availability and prices, and I found that they are quite expensive and not available in Tunisia. So I changed everything to JST-XH connectors.

For the GPS modules, I'll have to simply change the connectors.

When going through the schematics, I found a lot of mistakes I later fixed regarding grounding between the power lines and the battery's connector, and the USB ESD protection.

I also got confused regarding the VDD33USB (An internal 3.3V supply for the USB PHY). I thought that it was mandatory to connect it to 3.3V according to the datasheet, but I then found that the LQFP100 package I'm using already does that internally.

I left some pins not connected. Those didn't require any special features, so they could be hooked to any GPIO available. So to make the PCB routing easier, I left them disconnected to later connect them to the closest GPIO pin.

Tomorrow I'll tidy up the schematic, and look at it very closely to catch any mistake, before hopping into the painful, yet enjoyable routing process :)

<img width="4960" height="3507" alt="image (1)" src="https://github.com/user-attachments/assets/b607d57d-c36e-42ca-bb94-52dbbcac0682" />

**Total time spent: 5.42 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/3U616glpNe8S/timelapse-3U616glpNe8S.mp4
- https://public.lapse-hackclub.link/timelapses/SQTYJTAP5M8g/timelapse-SQTYJTAP5M8g.mp4

# Entry 4
- ID: 10548
- Author: Oussama NAOUAR
- Created At: 2026-05-31T01:57:54Z

## Content

**31-05-2026**

Today, I decided to tidy up the schematic sheet and check everything closely before moving to the serious work : **PCB Routing.**

So I divided the sheet into sections and tried to label everything and make it as clean as possible.

And in the end, I accidentally made a perfect poster :

<img width="4960" height="3507" alt="image (3)" src="https://github.com/user-attachments/assets/6630ad94-1969-4db0-a055-c4d9056caa48" />

It came out so clean :) I might actually print it on an A3 sheet.

Next, I had to check the connections to be sure that everything will work properly.

I looked for any disconnected pins, and I found that I didn't power the 3.3V linear regulator from the 5V line. So I fixed it.

Other than that, I didn't really find any other issues.

Then, using the "Highlight Nets" feature in KiCad, I checked that every component is correctly connected to the STM32 microcontroller, and checked that every GPIO was only used once to avoid conflicts.

Luckily, everything was fine.

I disconnected the safety switch pin. Since it didn't require any special GPIO, I will wire it later after doing the PCB layout to the closest pin available, just like I did last time with the Neopixels, buzzer, and the MicroSD card reader's CD pin.

And finally, I checked that every component gets inserted correctly in the PCB editor.

Now I can say that the schematic is complete.

Next time, I will start doing the PCB layout and routing. It will be fun :)

**Total time spent: 1.65 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/0tKRoGTNL8fm/timelapse-0tKRoGTNL8fm.mp4

# Entry 5
- ID: 10827
- Author: Oussama NAOUAR
- Created At: 2026-06-01T04:23:19Z

## Content

**31-05-2026**

Today, I did the layout of the PCB to make it ready for routing.

I had to delicately set the location of every component to make it easy to route it later.

I changed some footprints in the process to make the PCB more compact and lighter.

I also fixed some connections in the schematic of the SD card reader's CD and CMD pins.

The most difficult thing was to find a clean location for the barometer away from every other component, while keeping the I2C pins of the MCU as close as possible. I also had to clear the barometer from the PCB edges to avoid getting it close to other high power components when building the vehicles like ESCs or PDBs.

I followed the schematic to get the components as close to eachother as possible since the nets in the PCB editor were very confusing, especially since they tried to show me ground. I will ground the entire PCB, so I won't need to route GND.

I made some mounting holes to be able to secure the PCB to its future 3D printed case.

Now, this should be the final layout of the PCB.

<img width="1057" height="782" alt="image 4" src="https://github.com/user-attachments/assets/f14b62da-a406-4154-9f3a-d0c32d6b0a45" />

<img width="1080" height="813" alt="image 5" src="https://github.com/user-attachments/assets/d9ca7d65-ca11-45fe-a121-2dce1e2f611b" />

Let's hope that I won't have to change it later when routing.

Next time, I'll finish wiring the missing pins in the schematics, and finally start routing. 

**Total time spent: 3.62 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/OZPm7NW8XQ7W/timelapse-OZPm7NW8XQ7W.mp4
- https://public.lapse-hackclub.link/timelapses/yzqkGx8MOcNE/timelapse-yzqkGx8MOcNE.mp4
- https://public.lapse-hackclub.link/timelapses/1vB0S8uUm_CX/timelapse-1vB0S8uUm_CX.mp4

# Entry 6
- ID: 11046
- Author: Oussama NAOUAR
- Created At: 2026-06-02T03:31:10Z

## Content

**01-06-2026**

Today, I started routing the PCB. But first, I had to change the buzzer's location since it is much taller than the JST-XH connector, hence it will make the 3D printed case harder to design.

Then, I configured the board to match JLC PCB production constraints.

And finally, I started routing.
I routed the 5V Buck converter along with the 3.3V regulator. When routing these components, I thought about flipping them to the back copper layer to make power distribution easier, but apparently that's not a great idea, and I should keep the 2nd layer as a solid ground layer, and as a backup if routing gets difficult and tracks start crossing.

It is better to have a separate layer for power distribution, but I don't want to make my PCB 4 layers, as it will be more expensive.

I also routed some pull-up resistors, and the USB-C connector ESD protection on the data lines.

I also oriented the IMU correctly to match the orientation found on the Pixhawk controllers, which is the default orientation Ardupilot expects, meaning the X axis aligned with the forward direction. And then, I routed the IMU to the MCU and its resistors and capacitors.

<img width="1144" height="807" alt="image 6" src="https://github.com/user-attachments/assets/209f19f7-b5db-4a6a-a61d-d0b96163fcb1" />

**Total time spent: 1.92 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/hR7qEU7FoYo1/timelapse-hR7qEU7FoYo1.mp4
- https://public.lapse-hackclub.link/timelapses/XRqZXaXq_7yD/timelapse-XRqZXaXq_7yD.mp4
- https://public.lapse-hackclub.link/timelapses/YGGd4asNKs-l/timelapse-YGGd4asNKs-l.mp4

# Entry 7
- ID: 11291
- Author: Oussama NAOUAR
- Created At: 2026-06-03T03:52:44Z

## Content

**03-06-2026**

Today I made a lot of progress in the PCB routing.

I finished routing the data lines of all the components.

It became very difficult when tracks started to cross, as a lot of components are very sensitive to noise, and vias might make them unstable.

I had to re-route some components a couple of times like the MicroSD card reader, the barometer, the GPS and magnometer headers.

I also had to change some connections in the schematics to make routing easier. Of course I only did that on pins that required basic GPIO capabilities.

I wanted to change the buzzer's GPIO pin, but most of the timer pins were already used for other components. The buzzer uses PWM so I had to wire it to a GPIO assigned to a timer.

Now all that's left is routing the 5V and 3.3V lines, and making ground planes on the top and bottom layers.
 
<img width="1138" height="823" alt="image 7" src="https://github.com/user-attachments/assets/d321b1ff-ad83-4407-9bed-e1d7b469a161" />

**Total time spent: 1.83 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/1WGJ-JmlR4-i/timelapse-1WGJ-JmlR4-i.mp4
- https://public.lapse-hackclub.link/timelapses/5YpJLUHaA2R9/timelapse-5YpJLUHaA2R9.mp4

# Entry 8
- ID: 11522
- Author: Oussama NAOUAR
- Created At: 2026-06-04T03:32:55Z

## Content

**03-06-2026**

Today I finished routing the PCB. But it took a lot of work to get there.

First of all, when I was thinking about the vehicles I can build around this flight controller, I thought of autonomous planes, quadcopters, boats, and rovers. And some of these required obstacle avoidance while others required a precise ground altimeter.

Both of these features needed a Lidar, and I forgot to place headers for that purpose. So I added to UART headers. They can also be used to connect a companion computer like a Raspberry Pi.

I then finished routing the power distribution tracks carefully. I had to move or change some existing tracks in the process. And then I made a ground fill on both the front and back layers. 

I discovered that the ground fill does not automatically ground every pin that's connected to GND in the schematics. Some pins had to be connected to ground stitching vias, and ground stitching vias were required to bring GND to some isolated islands.

I also struggled to find the unconnected pins after adding the ground fills since the nets became hardly noticeable.

After that, I thought about an autonomous plane, and remembered that the ESC outputs can also be used for servos. I forgot about this since my next project will not require servos. And 10 outputs really limits the versatility of the controller for large vehicles. So I wanted to add 2 other outputs to bring the total to 12.

In the process of looking for timer pins, I discovered that the receiver PPM/SBUS input pin was connected to a timer already used by one of the ESC outputs, and did not feature UART RX pin for SBUS mode. So I fixed that and wired my new outputs.

And finally, I assigned 3D models to the footprints that didn't feature one. 

I realized that I placed the MicroSD card reader very far inwards so I had to move it a bit, which led to making all of the connections all over again.

Next time I'll check that everything is okay, and start modeling the 3D printed case and preparing the config file for ArduPilot.

<img width="1147" height="822" alt="image 8" src="https://github.com/user-attachments/assets/10f92123-425b-481c-a9ad-0ed4ada3333f" />

<img width="1139" height="852" alt="image 9" src="https://github.com/user-attachments/assets/8483fee2-e376-435c-8a2f-26c984ed5143" />

**Total time spent: 5.03 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/kaDRAMpOwbxL/timelapse-kaDRAMpOwbxL.mp4
- https://public.lapse-hackclub.link/timelapses/ESFAm60eBdBg/timelapse-ESFAm60eBdBg.mp4
- https://public.lapse-hackclub.link/timelapses/V_8lumF8FP5-/timelapse-V_8lumF8FP5-.mp4

# Entry 9
- ID: 11708
- Author: Oussama NAOUAR
- Created At: 2026-06-04T21:05:47Z

## Content

**04-06-2026**

After remembering that the ESC outputs are also used to power servos, I had to think of a way to power them.

Since most ESCs feature a BEC that can be used to power the flight controller or RC receiver, I thought about isolating the 5V pins of the servo headers from the main 5V circuit of the onboard buck converter. That way the servos will be powered by the BEC of the ESCs and they won't overload the buck converter.

I also added a jumper to connect both 5V rails in case I want to power the flight controller using a ESC BEC.

I then exported a STEP file of the PCB with the tall components to make the enclosure later.

<img width="1137" height="822" alt="image 10" src="https://github.com/user-attachments/assets/7877134f-af5f-4312-b04f-0bb1b615bdb8" />

**Total time spent: 0.5 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/9WJQxDBIjpaa/timelapse-9WJQxDBIjpaa.mp4

# Entry 10
- ID: 11768
- Author: Oussama NAOUAR
- Created At: 2026-06-05T03:56:34Z

## Content

**05-06-2026**

This time, I made the configuration files for Ardupilot.

These are used to tell the firmware about all of the hardware that the flight controller is able to use.

I saw that Ardupilot supports the MPU-9250 that integrates a gyroscope, accelerometer and a magnometer, and since it has the same pinout and footprint as the MPU 6500 I used (Just a basic 6-axis accelerometer and gyroscope), I swapped it in the PCB.

I also had to re-route the Neopixel header pins because these require timer channels, not just any GPIO pin.
That now created 4 extra PWM channels if I want to use them for servos or ESCs.

And finally, I wanted to generate the firmware to get over with it, but unfortunately I encountered a problem because I did not clone the Ardupilot github repo on my computer, I just downloaded it as zip and extracted it.

When I tried cloning the repo, I got an error.

It's already 5AM, so I will go to sleep and try again next time.

<img width="1920" height="1020" alt="image 11" src="https://github.com/user-attachments/assets/f38f13c8-0589-402d-af4e-84659fc720e3" />

**Total time spent: 3.25 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/TIoPenXLX0ha/timelapse-TIoPenXLX0ha.mp4
- https://public.lapse-hackclub.link/timelapses/KNXgOP90Li3v/timelapse-KNXgOP90Li3v.mp4
- https://public.lapse-hackclub.link/timelapses/7yrqKsOiUFEI/timelapse-7yrqKsOiUFEI.mp4

# Entry 11
- ID: 11985
- Author: Oussama NAOUAR
- Created At: 2026-06-06T04:00:45Z

## Content

**05-06-2026**

Today I prepared the Ardupilot (Arducopter) firmware for the flight controller.

I started following the official Ardupilot documentation to build the bootloader for the MCU, and the thing is that they did not mention which OS to use to build it. So naturally I started working on Windows.

Turns out that the porting guide and the repository were made for Linux, but I thought that with some adaptation and some help coming from AI, I could edit the python scripts and make them work on Windows.

It worked a bit at first, but then I realized that every step was made for Linux, hence every step required some kind of modification.

Eventually, errors grew larger and larger without a lot of information, especially inside a very large directory, so I rebooted into Ubuntu and started everything from the start. I couldn't use the repo cloned on Windows because windows adds a "\r" at the end of each line, which Linux doesn't understand.

I tried to avoid Ubuntu in the beginning because that would require starting everything all over again, and I also thought that accessing files from the Windows partition was restricted.

I corrected some mistakes in the hardware config file I made yesterday I found that Ardupilot for some reason doesn't recognize the CTS and RTS pins of USART2 I assigned for the telemetry module, so I ditched those for now until I find a solution with Ardupilot developers on Github.

At the end, I could finally build the ArduCopter firmware with which I'm gonna test the board when it arrives.

I really got frustrated a lot since Ardupilot lacked some documentation, and having errors with every step really made me sick. 

I hoped for a 6-hour lock-in session today, but I ended up barely reaching 2 hours. Programming really demotivates me when it doesn't go smoothly :/

Tomorrow I'll be making the 3D printed case, Zine page, and Github repository hopefully. I really want to submit this project as soon as possible.

<img width="967" height="135" alt="image 12" src="https://github.com/user-attachments/assets/3bfce022-a086-4b5b-9ee9-56eb2c29db43" />

**Total time spent: 2.05 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/ra6n836kwZNi/timelapse-ra6n836kwZNi.mp4
- https://public.lapse-hackclub.link/timelapses/jeDsJc2tHGZH/timelapse-jeDsJc2tHGZH.mp4
- https://public.lapse-hackclub.link/timelapses/gCitkLFifSqH/timelapse-gCitkLFifSqH.mp4

# Entry 12
- ID: 12189
- Author: Oussama NAOUAR
- Created At: 2026-06-07T03:24:00Z

## Content

**07-06-2026**

Unfortunately, I didn't quite do what I wanted today. Some very bizarre lack of motivation.

I started making the 3D printed case for the flight controller.

I almost finished it, I will just need to add a breathing hole for the barometer and a small hole for the power LED. The thing is that I didn't export the LED in the STEP file, so I'll do it tomorrow.

I also have to add some kind of mechanism to bring the buttons to the top so that they can be accessible. I already have an idea in my mind.

I really need to work more efficiently and with more motivation. I want to submit this project as soon as possible to be able to move onto something else.

<img width="1242" height="682" alt="image 13" src="https://github.com/user-attachments/assets/1ab434ea-2e2f-4fbc-b078-009e75f75cb1" />

**Total time spent: 2 hours**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/JxsGQpetfv-G/timelapse-JxsGQpetfv-G.mp4
- https://public.lapse-hackclub.link/timelapses/E6G5NEI2urmG/timelapse-E6G5NEI2urmG.mp4

# Entry 13
- ID: 12395
- Author: Oussama NAOUAR
- Created At: 2026-06-07T23:37:57Z

## Content

**07-06-2026**

I finished making the 3D printed case for the flight controller PCB.

I had to export the STEP file again from Kicad to know exactly where the power LED was.

I had to fix a lot of mates and relations since I replaced the PCB model.

I made some swing arms that will be used to press the buttons.

I also made a hole for the LED and the barometer.

Good thing I already made the barometer hole before replacing the PCB, because I later found out that I forgot to export it in the STEP file.

I also started preparing the Github repository. 

Next time I'll be making a sticker that will go on the top of the case that will have labels for each connector, put the remaining files inside of the repo, write the README, make the zine page and finally submit !

<img width="1043" height="633" alt="image 14" src="https://github.com/user-attachments/assets/3c14bbb6-88d8-4b23-9ca4-40b4a9f42dff" />

**Total time spent: 1.33 hours**

## Recording Links

- https://lookout.hackclub.com/api/media/3cdaa5c7-adb0-4cf9-916d-ba3b7ea85d7e/video.mp4

# Entry 14
- ID: 12639
- Author: Oussama NAOUAR
- Created At: 2026-06-08T23:01:14Z

## Content

**08-06-2026**

I decided to add the text directly on the enclosure top part since I'm gonna print it vertically and the text will look quite nice.

But when I booted up my computer and launched Solidworks to finish working on the enclosure, I found out that Solidworks had reverted to the previous version of the PCB, hence undoing all of the work I did yesterday.

I thought nothing of it, replaced the PCB again and got to work thinking that I might have forgotten to save or something like that. But after a long time working, I closed Solidworks and fired it back again, same issue.

The problem is that the older PCB version does no longer even exist on my computer, and when I tried the "Replace components" feature on Solidworks since it keeps the previous set mates, it didn't allow me to do that.

I even tried rebooting my computer, and nothing worked.

I added the parts in a nex assembly thinking that I can change the references there, but it did not work since everything was referred to the previous assembly.

So I gave up on that since the functional part of the case is already made, and started adding the texts. The errors don't matter for now. 

I kept slicing the file in real time to check that the text can be printed cleanly without supports, since it was very small.

Here is the final result :

<img width="931" height="741" alt="image 15" src="https://github.com/user-attachments/assets/dd410e09-1f32-4ff7-b581-306b3bf7e6cb" />

**Total time spent: 2.17 hours**

## Recording Links

- https://lookout.hackclub.com/api/media/f0c6f1f9-49be-42f0-8711-34b1e4097a51/video.mp4
- https://lookout.hackclub.com/api/media/57b68c84-9a10-471f-8170-62336971f86d/video.mp4
- https://lookout.hackclub.com/api/media/3719cee8-c81a-4a20-a507-653662cefb8f/video.mp4

# Entry 15
- ID: 13013
- Author: Oussama NAOUAR
- Created At: 2026-06-10T14:13:40Z

## Content

**09-06-2026**

This time, I created the Github repository and wrote the README.

I then added all of the files inside of the repo and it should be ready for submission.

I will leave the Zine page for another day until I make sure to obtain my Visa.

<img width="1137" height="280" alt="image 16" src="https://github.com/user-attachments/assets/430c0822-b04a-4a66-9971-1cceb5354423" />

**Total time spent: 1 hour**

## Recording Links

- https://public.lapse-hackclub.link/timelapses/X6jQ5FHjqyFe/timelapse-X6jQ5FHjqyFe.mp4


# Entry 16

## Content

**25-10-2026**

To be honest, I've been very lazy lately. And even tho the only thing left was to prepare the manufacturing parts, I couldn't push myself to do it.

But today, I finally decided that I really need to finish this project and submit it.

This is my first time designing a PCBA project, so I don't really know anything about how to assign part numbers and later export the files. So I spent some time doing research and reading JLC PCB's documentation regarding this topic.

I first thought about manually assigning the part numbers, but there were A LOT of different parts and components. So I downloaded JLC PCB's manufacturing plugin for KiCad, as well as the [JLC PCB tools for KiCad](https://github.com/Bouni/kicad-jlcpcb-tools) plugin to make things easier and quicker.

I tried learning the designation of SMD resistors and capacitors to be able to quickly scrub through them, and fortunately, the 3rd party plugin I downloaded automatically gave me matching results for the components I select. But some parts didn't show up in the LCSC window of the plugin, so I had to manually select some components from the JLCPCB shop.

And with the help of AI, I chose the components I have never worked with before, especially sensitive components like oscillators for the MCU. Of course I had to double check each component's LCSC to make sure that it matches.

And halfway through the process, I wanted to change the buzzer for a more compact SMD model to make things less bulky and cleaner. But when I tried looking for the footprint of the SMD buzzer in the KiCad library, I couldn't find it. So I thought that it was maybe because I was using an older version of KiCad. So I updated it and took a break in the meantime.

But then, I still couldn't find the exact footprint for the MLT8530 buzzer, so I downloaded it manually, and re-routed the PCB accordingly. I also added a flyback diode to the buzzer's circuit.

I also had to edit parts of the routing in the process, and rebuild the copper fill areas, and add GND stitching vias.

And after finishing everything, I exported the files to get an idea about the cost and the ordering process of PCBA.

It was pretty straight forward in the JLCPCB JLCONE app, but I noticed that some components had been placed in a wrong orientation.

There were also some components that were out of stock, like the USB-C port, which is very unfortunate. So I will have to change the footprint of the port and re-route that next time.

So for next time, I will have to figure out the parts' orentations and replace parts that are out of stock.

<img width="497" height="252" alt="image 17" src="https://github.com/user-attachments/assets/4fb8c045-c490-44de-bc8f-f6f89e3cdc00" />

**Total time spent: 2.3 hours**

## Recording Links

- https://lapse.hackclub.com/timelapse/OEZgoDtq8jYN
- https://lapse.hackclub.com/timelapse/PJm1vy2bTJUb

# Entry 17

## Content

**17-12-2026**

Today I replaced the USB-C connector of the board with one that is actually in stock at JLC PCB.

I had to change the footprint and re-route some of its wiring, and I also had to edit the footprint to be able to connect the 4 shield pins to GND.

And then I exported the PCB and uploaded it to JLCONE to check the quote, components placement, and component stock.

I was surprised to see that another component went out of stock since last time.

Now I have to change the IMU (MPU-9250), the barometer, and the SD Card slot. The problem is that JLC PCB don't have any MPU-9250 ICU, so I might go back to the MPU-6500 which lacks a magnometer.

Also a lot of components were not oriented properly.

Next time I will try to finish everything and hopefully finish this project and submit it. I want to start other projects.

<img width="909" height="640" alt="image 18" src="https://github.com/user-attachments/assets/85765b55-0857-4a1d-8aa2-3e4c1fb58d3b" />

**Total time spent: 0.75 hours**

## Recording Links
- https://lapse.hackclub.com/timelapse/SUi_ffWoML1x

# Entry 18

## Content

**21-12-2026**

I started journaling my 17th entry, and when I tried attaching an image to the journal file and upload it to Github, I found out that no image was uploaded from the Fallout journal, and that local images were just uploaded in a messy way to the main repository folder.

So I spent a lot of time on saving and matching old journal images from the Fallout website, copied them to a new folder in my repo, pushed them, and put the github link for each one of them in my journal.

<img width="910" height="309" alt="image 19" src="https://github.com/user-attachments/assets/be6d92f6-f2f3-4301-8d16-7ee3b1e0125f" />

**Total time spent: 1 hour**

## Recording Links
- https://lapse.hackclub.com/timelapse/c2t3Ij_LxWrS
- https://lapse.hackclub.com/timelapse/nW1agjDk9_o9

# Entry 19

## Content

**21-12-2023**

Today I planned on finishing this project, but unfortunately that didn't happen :/
I got extremely close tho :)

The things that were left to fix were the parts that were out of stock, and the parts orientations.

I started with replacing the SD card slot. Unfortunately there was no exact replacement that could use the existing footprint, so I replaced the slot model. I had to redo the wiring and the routing for this new reader.

For the MPU-9250, I remembered that the MPU-6500 shares the exact same foorptint and wiring, it just lacks the magnometer inside. I decided to leave that part as is. When ordering, if JLC PCB restocks the MPU-9250, I'll order it, or else, I'll get the MPU-6500.

And finally for the barometer, I started searching for an exact replacement, and Gemini suggested swapping it for a Bosch BMP338 which is often more available, and offers greater performance.

But then I noticed that I could preorder the MS5611-01BA and keep the PCB as it is. But I decided to use the Bosch barometer instead. One thing about me is that I always want the best :)
So I redid the wiring and routing again to accomodate the new model.

As for the parts orientation, it got very late, so I had to log off. 

<img width="635" height="493" alt="image 20" src="https://github.com/user-attachments/assets/ac7df44c-f614-4955-971d-2f93b39f9ac7" />

<img width="693" height="419" alt="image 21" src="https://github.com/user-attachments/assets/4cc6dac6-9a06-448c-ba0f-78f1f9fb3f15" />

**Total time spent: 2.4 hours**

## Recording Links 
- https://lapse.hackclub.com/timelapse/H-kanxFt_ftC
- https://lapse.hackclub.com/timelapse/y6OuRWLLM-D1

# Entry 20

## Content 

**23-12-2026**

Today I decided to finish the last thing left, which is to fix the orientation of the parts on the PCB in the production files.

I first started by assigning the LCSC part numbers for the new components I replaced last time.

I then exported all of the manufacturing parts using the Fabrication Toolkit in KiCAD.

I opened the JLCONE app to upload the files to see if everything is alright and to check which parts are oriented wrong. But for some reason, no matter what I did, the JLCONE app didn't want to work for me, so I went on the [JLC PCB website](https://jlcpcb.com/)

At first, I started going through each component one by one and noting which way it should be rotated to go back and fix that later. But I discovered that JLCPCB allows you to rotate the components directly inside of the board preview, which saves a lot of time.

And in the end, the PCB will cost me around **$ 280**

Now all that's left before shipping is updating all of the files in my [GitHub repository](https://github.com/naouarouss2/Navion-FC) and organizing them.

<img width="918" height="715" alt="image 22" src="https://github.com/user-attachments/assets/bf941a20-c17f-42ef-b1ac-8d053d274242" />

<img width="365" height="121" alt="image 23" src="https://github.com/user-attachments/assets/f7223645-53b5-445f-ba01-23a1d6495b32" />

**Total time spent: 0.85 hours**

## Recording Links

- https://lapse.hackclub.com/timelapse/cCOaI6vMzcQy
- https://lapse.hackclub.com/timelapse/2-DbcD4WNNR3

# Entry 21

## Content

**26-12-2026**

This time I had to make sure that my project is ready to be submitted.

So I started by checking the files in my repository and putting new/edited ones.
I copied my new PCB schematics and routing, and made sure to add all of the libaries that I manually downloaded/included. I also included the production files and a newly exported STEP file.

I then edited the README file and added new images of the schematic and PCB.

After that, I headed to the Forge website to check the submission requirements and see if I missed something.

I created a BOM table on Excel and exported it as CSV to include it in the repo and README.

I remembered to check the my project pitch on Slack to see if it was still relevent, but it wasn't. The BOM estimation is way off, and I didn't put a tier. And for some reason, I couldn't edit my pitch.

By the time of writing this journal, I was told that it wasn't necessary to edit the pitch, so I'll leave it like that.

And now, finally, after almost 6 months and 48 hours of work, my project should be ready to be submitted !

**Note to reviewer : Total project time should be 47.81 hours, as some work was recorded using Lookout when Lapse was down in the summer, so it wasn't synced to Hackatime. You can verify that by checking my journaled time, and by checking my [Fallout journal](https://fallout.hackclub.com/projects/3955). I also did some off-screen work that I forgot to record, to adapt the journal header format. I don't know how it can be counted, but it took some time.**

**Also a previous submission got rejected in another program because emojis in the README made it look like AI. However, it's not. I lapsed writing the README.**

**BOM total is an approximation as the MPU-9250 is out of stock. So the total is $262.28 + IMU price**

<img width="897" height="335" alt="image 24" src="https://github.com/user-attachments/assets/a4942f8c-d388-4d0e-8f63-ce4f5a0506c1" />

**Total time spent: 0.9 hours**

## Recording Links

- https://lapse.hackclub.com/timelapse/-P3MAZO9htEM
- https://lapse.hackclub.com/timelapse/FzBghvZH6fA8
