## Parts Overview

For a complete list of the parts needed for this build, consult the [BOM](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/tree/master/hardware). Here's a photo of everything laid out.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7773.jpg?raw=true)

### Step 1: Preparing the OLED displays

Before beginning the module build, you will need to modify one of the two OLED displays by desoldering a single SMD resistor that sets the OLED's I2C address, moving its position, and desoldering it into the new position. This allows the Terminal Tedium to use both OLED displays at once, since they will each have a unique I2C address. 

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7775.jpg?raw=true)

In the example below, the resistor will be moved from the 0X78 address to the 0X7A address.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7774.jpg?raw=true)

You can desolder the LED by using a soldering iron or a hot air rework station.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7778.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7781.jpg?raw=true)

### Step 2: Building the Pi Hat

2. Solder Pi Hat board
    1. 2 x 20 header
    2. 1 x 10 header (optional - used to allow access to unused GPIO pins for later experimentation)
    3. 2 x 4 power headers

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7786.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7787.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7788.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7789.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7791.jpg?raw=true)

### Step 3: Adding the OLED displays to the front panel

    1. OX7A on top
    2. Place 4 screws from the front of the panel, then immediately add a nut to each
    3. Put the OLED in place, then add another nut to each screw and gently tighten it down

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7793.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7794.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7795.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7797.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7798.jpg?raw=true)

### Step 4: Adding the panel mount USB cables to the front panel

    1. Unscrew the 2 screws from the front panel mount on the cable
    2. Position the USB panel mount, then screw the screws back in through the panel.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7799.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7800.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7801.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7802.jpg?raw=true)

### Step 5: Adding the Pi Hat to the Pi, and connecting the module's OLED displays to the Pi Hat

If you're adding the Little Traverse Bay OLED to an existing Terminal Tedium module, you'll need to follow steps 1 and 2 below. If you are building the Little Traverse Bay OLED along with building a new Terminal Tedium module, you should pick up at step 3 as you are building your Terminal Tedium.

1. Remove the Pi from the Terminal Tedium

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7806.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7807.jpg?raw=true)

2. Remove the front panel from the Terminal Tedium

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7808.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7810.jpg?raw=true)

3. Next, you will add the Pi Hat to the Terminal Tedium board.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7809.jpg?raw=true)

You will need to add an appropriate number of standoffs to ensure that the Pi Hat and Pi are physically supported. In the example shown below, several standoffs were used to ensure proper height. This distance may vary depending on the length of headers used.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7812.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7813.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7814.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7816.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7818.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7819.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7821.jpg?raw=true)

4. Add the jumper cables to connect each OLED to the Pi Hat. IMPORTANT: You will need to carefully look at both the Pi Hat and the OLED boards to make sure each jumper cable goes to the correct location. There are 4 individual connections: 3.3V (also shown as VCC), GND, SCL, and SDA. These may be arranged in different orders on the Pi Hat compared to the OLED boards, so check this carefully.

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7822.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7823.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7824.jpg?raw=true)

![](https://github.com/NorthCoastModularCollective/Little-Traverse-OLED/blob/master/build_guide/IMG_7825.jpg?raw=true)