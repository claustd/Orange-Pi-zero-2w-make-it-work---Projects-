**ILI9341 TFT Setup Guide for Orange Pi Zero 2W**

*Target Device*: Orange Pi Zero 2W (Allwinner H616/H618)
*OS*: Armbian (Linux 6.x)
*Screen*: 2.4" TFT ILI9341 (320x240)
*Interface*: SPI1 (with software-forced Chip Select)

**1. Overview**

This guide details how to enable a generic 2.4" ILI9341 SPI TFT screen on an Orange Pi Zero 2W.

The Challenge: The hardware default for SPI1 uses Pin 26 for Chip Select (CS1), but standard wiring often uses Pin 24.
The Solution: We use a custom Device Tree Overlay (DTS) to force Pin 24 to act as Chip Select via software GPIO, bypassing the hardware restriction.

**2. Wiring Configuration**

Please verify your physical connections match the table below exactly.

|TFT Pin| OPi Pin| Function| Notes|
|-------|--------|---------|-------|
|VCC|Pin 1|3.3V Power|Logic Power|
|GND|Pin 9|Ground|Common Ground|
|CS|Pin 24|SPI1_CS0 (PH5)|Controlled via GPIO in DTS|
|RESET|Pin 13|GPIO (PH3)|Active Low Configuration|
|DC/RS|Pin 22|GPIO (PI6)|Data/Command Select|
|MOSI|Pin 19|SPI1_MOSI (PH7)|Data Line|
|MISO|Pin 21|SPI1_MISO (PH8)|Data Line|
|SCK|Pin 23|SPI1_CLK (PH6)|lock Line|
|LED|Pin 17|3.3V Power|Backlight (Always On)|

**3. The Device Tree Overlay**

We must create a custom overlay file to tell the kernel how to talk to the screen.

*Step 1:* Create the file.

`nano ili9341_spi1.dts`


Step 2: Paste the following code exactly.

```
/dts-v1/;
/plugin/;

/ {
    compatible = "allwinner,sun50i-h616";

    fragment@0 {
        target = <&spi1>;
        __overlay__ {
            status = "okay";
            #address-cells = <1>;
            #size-cells = <0>;

            /* CRITICAL: Force Pin 24 (PH5) as Chip Select using GPIO */
            /* Bank H(7), Pin 5, Active High(0) */
            cs-gpios = <&pio 7 5 0>; 

            ili9341@0 {
                compatible = "ilitek,ili9341";
                reg = <0>;  /* Virtual Chip Select 0 */
                spi-max-frequency = <16000000>; /* 16MHz safe speed */
                rotate = <90>;
                bgr;
                fps = <30>;
                buswidth = <8>;
                
                /* Reset: Bank H(7), Pin 3, Active Low(1) */
                reset-gpios = <&pio 7 3 1>; 
                
                /* DC: Bank I(8), Pin 6, Active High(0) */
                dc-gpios = <&pio 8 6 0>;    
                
                debug = <0>;
            };
        };
    };
};
```

**4. Installation Steps**

*1. Compile and Install*

Run the Armbian overlay tool to compile and install the file you just created.

`sudo armbian-add-overlay ili9341_spi1.dts`


*2. Verify Boot Config*

Open the boot configuration file:

`sudo nano /boot/armbianEnv.txt`


Check: Ensure the following lines are present. This ensures the hardware SPI bus is turned on AND your custom file is loaded.

```
overlays=spi1-ph
user_overlays=ili9341_spi1
```


*3. Reboot*

`sudo reboot`


**5. Enabling the Desktop (X11)**

If you want the graphical desktop to show on the small screen.

*1. Install the Framebuffer driver:*

```
sudo apt-get update
sudo apt-get install xserver-xorg-video-fbdev
```

*2. Configure Xorg:*
Create the file `/etc/X11/xorg.conf.d/99-fbdev.conf`:

`sudo nano /etc/X11/xorg.conf.d/99-fbdev.conf`


Paste this content:

```
Section "Device"
  Identifier "tft"
  Driver "fbdev"
  Option "fbdev" "/dev/fb0"
EndSection
```

*3. Restart the Display Manager:*

`sudo systemctl restart lightdm`

**6. Troubleshooting**
 * Check Kernel Messages:
   Running dmesg | grep ili9341 should return a line mentioning spi1.0.
   * If it says spi0.0: The overlay is targeting the wrong bus.
   * If nothing appears: The overlay is not loaded in armbianEnv.txt.
 * Check GPIO Status:
   Running sudo gpioinfo | grep "spi1 CS" should show active-low [used].
   * If it says unused: The cs-gpios line in the DTS is incorrect or failed to compile.
 * Black Screen (Backlight IS On):
   This is usually an incorrect Reset Polarity. Ensure reset-gpios in the DTS ends with 1 (Active Low).
 * Black Screen (Backlight IS Off):
   Check physical power connection to Pin 17 or Pin 1.
