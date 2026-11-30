# Ergo-V-2 Split Keyboard
![Ergo-V-2](assets/assembled.jpg)

Ergo-V-2 is an open-source [QMK](https://qmk.fm/) powered, wired, ergonomic, split mechanical keyboard.<br>
It is a smaller and slightly refined version of [Ergo-V-1](https://github.com/VPavliashvili/Ergo-V-1), for the lovers of Corne style thumb cluster without lots of keys.<br>
This repository aims to answer three questions
 * Why? is this keyboard even a thing
 * What? is this keyboard
 * How? to build one and flash a firmware

> [!NOTE]
> AI disclaimer: Ergo-V-2 STL files are made with help of [Claude](https://claude.ai) based on Ergo-V-1 f3d file, which on its part is based on [Ergo-S-1](https://github.com/wizarddata/Ergo-S-1).  
> That's also the reason why there are only STL files and no STEP or f3d file here: Claude generated the STL mesh directly instead of modeling it in CAD, so it was not able to provide a STEP file in a sensible way.

<details open>
<summary><h2>Table of Contents</h2></summary>

- [Why?](#why)
- [What?](#what)
- [How?](#how)
  - [BOM](#bom)
  - [Tools](#tools)
  - [Case](#case)
  - [First steps](#first-steps)
  - [Now its time to start soldering rows and columns matrix](#now-its-time-to-start-soldering-rows-and-columns-matrix)
  - [Add ports to the case](#add-ports-to-the-case)
  - [Flash pro micros and prepare for final gpio connections](#flash-pro-micros-and-prepare-for-final-gpio-connections)
  - [Final touches](#final-touches)
- [Gallery](#gallery)
- [License](#license)
  - [Additional Attribution](#additional-attribution)

</details>

<a id="why"></a>
## Why?
After using Ergo-V-1 for a while I realized that there are still few things I want to change
 * Getting rid of unnecessary keys
   * With the Corne style thumb cluster most of the keys on the Kinesis style layout became unnecessary for me, so Ergo-V-2 only keeps 60 keys (30 per half)
 * More physical space between the two halves for mouse movement
   * Useful if you keep your mouse between the halves instead of next to the keyboard
 * 2u control key for gaming
   * Bottom left key is 2u now, so you can easily reach it with your pinky whether you are using standard WASD or you have shifted them to the right (ESDF) as a separate layer for better ergonomics.  
     Personally I have such a layer, you can check `_GG` layer in my [keymap](https://github.com/VPavliashvili/qmk_firmware/tree/master/keyboards/handwired/ergo_v_2/keymaps/mine) if you are interested
 * One-piece top case
   * On Ergo-V-1 thumb cluster and keywell were not solidly connected on the left and right sides, those parts were just touching each other, which caused mild crackling feelings while typing.  
     Making the top case one-piece makes the build sturdier and avoids that issue
   <details>
    <summary>Picture of what I mean (Ergo-V-1)</summary>

    ![ergo_v_1_case_gaps](assets/ergo_v_1_case_gaps.png)
   </details>

<a id="what"></a>
## What?
Smaller and slightly refined version of Ergo-V-1, for the lovers of Corne style thumb cluster without lots of keys
 * 60 keys in total, 4x6 keywell and 6 thumb/bottom keys per half
 * One-piece top case and a separate bottom plate per half
 * Wired, QMK powered, halves are connected via TRRS cable
 * Pro Micro is mounted on the bottom plate and connected to the matrix with jumper wires, so you don't need to solder anything on it

<a id="how"></a>
## How?
#### This section walks through the build process step by step
> This build shares most of the steps with [Ergo-V-1](https://github.com/VPavliashvili/Ergo-V-1#how), so if something is unclear here you might find more details there.  
> Just keep in mind that case, matrix and firmware are different, so avoid repeating the parts which are specific to Ergo-V-1

<a id="bom"></a>
#### BOM
| Qty |Item                                      |Notes                                              |
|----:|------------------------------------------|---------------------------------------------------|
|  60 |Key switches                              |                                                   |
|   2 |Arduino Pro Micros (ATmega32u4)           |                                                   |
|  60 |1N4148 Diodes                             |                                                   |
|  10 |M3 countersink screws                     |5 per half                                         |
|  10 |M3 heat set inserts                       |5 per half                                         |
|  14 |Self adhesive silicone/rubber feet        |                                                   |
|   2 |TRRS jack                                 |This build uses PJ320a                             |
|   1 |TRRS cable                                |                                                   |
|   2 |Momentary switch                          |This build uses 3x6x4.3mm sized ones               |
|   1 |USB-C Female to Female adapter            |Used to connect Pro Micro to incoming PC usb cable |
|   1 |USB-C Male to Male short cable            |Used to connect Pro Micro to Female to Female adapter|
|  60 |Keycaps                                   |4 of them are 2u. For the middle 2u keys in the thumb clusters I advise taking numpad `Enter` and `+` keycaps<br>Other two 2u keycaps are for the `Ctrl` keys at the bottom: numpad `0` can be useful for the left one (or any other key with the same size if it comes with your keycap set), if not, `Backspace` can fill the right one<br>Any profile should be fine, I tested XDA, ASA, Cherry and OEM myself<br>but OEM stands out because reaching `Q` and `Tab` as well as `P` and `\` keys is easier with this particular profile for some reason (at least for my hands)|
|     |Solid 22AWG tinned copper wire            |Used for column wiring. It was slightly rough to work with, so 20AWG or slightly thinner ones should also work|
|     |Female jumper wires                       |Used to connect columns, rows and ports to the pro micro pins without soldering|

<a id="tools"></a>
#### Tools
| Item                                      |Notes                                              |
|-------------------------------------------|---------------------------------------------------|
|Soldering Iron                             |                                                   |
|Tweezers                                   |Helpful for positioning diodes and small components|
|Wire cutters                               |For trimming diode legs and wires                  |
|Hot Glue Gun                               |Required. Used to stick all 60 switches, TRRS jack, reset switch, USB-C female port in the top case<br>and the USB-C male cable (which connects to the pro micro) on the bottom plate|
|Screwdriver for M3 countersink screws      |For final assembly                                 |
|Soldering iron tip for heat set inserts    |Optional but makes insert installation easier      |
|Multimeter                                 |Optional but very helpful for finding bad joints   |

<a id="case"></a>
#### Case
Stl files are included in the [assets](assets) directory
 * [ergo-v-2-topleft.stl](assets/ergo-v-2-topleft.stl)
 * [ergo-v-2-bottomleft.stl](assets/ergo-v-2-bottomleft.stl)

These are for the left half, for the right one just mirror them in your slicer<br>
> If you don't have a 3d printer try using any 3D printing service in your area

<a id="first-steps"></a>
#### First steps
 * Install heat inserts into the top case
 * Install all 60 switches into the top case
 * Hot glue switches, it's required since they are not held by anything else

<a id="now-its-time-to-start-soldering-rows-and-columns-matrix"></a>
#### Now its time to start soldering rows and columns matrix

  Before we start soldering, let's take a look at the matrix physical scheme
  <a id="schm"></a>
  ![schema](assets/schema_left.png)
  This picture shows wiring schema for the left half (bottom view).  
  For the right one, just mirror everything and you're good to go

  * At first solder columns, each column has its own color on the schema
    > I used solid 22AWG tinned copper wire (see [BOM](#bom)), it was slightly rough to work with, so 20AWG or slightly thinner ones should also work
  * Now we can solder diodes and complete rows. Using only the diode components is sufficient for this step  
    You need to solder a single diode on each switch, make sure that anode side (light color) is soldered on one of the switches metal leg  
    and cathode side (black color) is accessible for another diode to get soldered on, this way you get a kind of chain made by the diodes attaching each other with cathode ends.  
    > Keep in mind that bottom row (3 keys) and thumb cluster (3 keys) are the same row, so chain all 6 of them together
    <details>
     <summary>picture</summary>

     ![columns_and_rows_soldered](assets/columns_and_rows_soldered.jpg)
    </details>
  * Then solder jumper wires to each column's and row's end, which eventually will be plugged into the pro micro pins  
    Also don't forget to insulate each of them to avoid shorting with other components
    <details>
     <summary>pictures</summary>

     ![column_jumper_wires](assets/column_jumper_wires.jpg)


     ![row_and_column_jumper_wires](assets/row_and_column_jumper_wires.jpg)
    </details>

Finished right half should look like this
![right_half_matrix](assets/right_half_matrix.jpg)

<a id="add-ports-to-the-case"></a>
#### Add ports to the case
> Unlike Ergo-V-1, do this step only after the matrix is done. Because of the one-piece top case, soldering columns and the top row becomes very difficult if the ports are already glued in their places

 * Hot glue TRRS jack, reset switch and female to female adapter in their respective cutouts  
   > **Caution:** because top case is one-piece now, reaching these cutouts with hot glue gun has become impractical compared to Ergo-V-1, so take extra caution here.  
   > Make sure each part sits correctly in its cutout before the glue cools down, and don't let the glue get inside the ports

   > I suggest that, at first solder wires to the reset switch and TRRS jack and then hot glue them into their respective places, it is much more practical this way  
   > Also keep in mind that you should use exact same solder pins on trrs jack for both halves
 * Put female jumper ends on the other side of the wires, this way you will plug them on the pro micro pins later instead of soldering
   <details>
    <summary>pictures</summary>

    ![trrs_jack_wires](assets/trrs_jack_wires.jpg)


    ![ports_wires_with_jumper_ends](assets/ports_wires_with_jumper_ends.jpg)
   </details>

<a id="flash-pro-micros-and-prepare-for-final-gpio-connections"></a>
#### Flash pro micros and prepare for final gpio connections

  At first you need to flash firmware on the pro micro (sometimes you might get faulty one unfortunately and its better to test it before actually connecting it to any of the component)
  * To flash it plug it into the pc
  * Firmware is located in the [firmware](firmware) directory, copy it into your [qmk_firmware](https://github.com/qmk/qmk_firmware) clone as `keyboards/handwired/ergo_v_2`  
    then follow the given [instructions](firmware/readme.md) (it's very similar to dactyl-manuform flashing process)
  * Then run the `lsusb` command and you should see something like this (if you are on windows/mac check the connected devices)
    > Bus 001 Device 031: ID feed:97c5 vpavliashvili Ergo-V-2

Now as we made sure both pro micros are working we can attach the USB-C male cable to them and hot glue it on the bottom plate. As shown in the picture below
![pro_micro](assets/pro_micro_on_bottom_plate.jpg)

Finally plug column, row and port jumper wires into the pro micro pins as shown in the [schema](#schm)
<details>
 <summary>You will end up with something like this</summary>

 ![connect_wires_to_pro_micro](assets/connect_wires_to_pro_micro.jpg)


 ![final_wires_1](assets/final_wires_1.jpg)


 ![final_wires_2](assets/final_wires_2.jpg)


 ![final_wires_3](assets/final_wires_3.jpg)
</details>

<a id="final-touches"></a>
#### Final touches
Now you can screw the bottom plate to the top case with the M3 countersink screws  
Stick the feet on the bottom plate (7 per half)  
Install keycaps  
Plug TRRS cable between two halves and then USB-C to PC
> Left half is the master, so USB cable should go into the left half  
> Also don't plug or unplug TRRS cable while the keyboard is connected to the PC, it can damage pro micro

You are good to go

<a id="gallery"></a>
## Gallery
![gallery_1](assets/gallery_1.jpg)
![gallery_2](assets/gallery_2.jpg)
![gallery_3](assets/gallery_3.jpg)
![gallery_4](assets/gallery_4.jpg)
![gallery_5](assets/gallery_5.jpg)
![gallery_6](assets/gallery_6.jpg)

<a id="license"></a>
## License
Same as [Ergo-V-1](https://github.com/VPavliashvili/Ergo-V-1#license), all the license information can be seen on the original Ergo-S-1 repo page under [SOURCE](https://github.com/wizarddata/Ergo-S-1/tree/6bc2e609038da9b6365213c202cfba3e1e582553/SOURCE) directory<br>
Other stuff that I added by myself also falls under same licence

<a id="additional-attribution"></a>
### Additional Attribution
Switch bases are taken from [Cygnus](https://github.com/juhakaup/keyboards) fusion files  

And of course big thanks to [wizardkeybords](https://github.com/wizarddata/), the original author of ERGO-S-1
