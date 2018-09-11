# punty level  
#### _a sonic level for glassblowing_

The punty level uses an arduino and small accelerator to check the level of a pipe or punty when blowing glass. The idea is to provide auditory feedback to a gaffer that will tell them when they are tilting the pipe/punty to far. This will hopefully act as a great learning tool for beginners and be a fun toy for more experience glass workers. 

In order to make a punty level, you'll need to be able to solder (if you can't check out [this tutorial](https://learn.adafruit.com/adafruit-guide-excellent-soldering/tools)) and have access to a 3D printer (a lot of libraries and universities offer access for a small fee, or you can upload the .STL file to a service like [makexyz](https://www.makexyz.com/) or [Shapeways](https://www.shapeways.com).  With these requirements taken care of, follow the guide below and enjoy!

Below is a list of needed materials and where to find them, a detailed set of instructions for 3D printing and assembling the level and a breif description of the arduino code. 

***
### Parts List

* [Adafruit 32u4 Basic Proto Feather](https://www.adafruit.com/product/2771)
* [Adafruit MMA8451 3-Axis Accelerometer](https://www.adafruit.com/product/2019)
* [350mAH Lithium Ion Polymer (Lipo) Battery](https://www.adafruit.com/product/2750)
	* If this is out of stock you can also buy it [here](https://www.amazon.com/dp/B0767F5955/ref=cm_sw_r_tw_dp_U_x_UmTLBbAZQ65YR)
* [Piezo Speaker](https://www.adafruit.com/product/1739)
* [Remcom RM-3.312s DC/DC Converter](https://www.mouser.com/ProductDetail/RECOM-Power/RM-3312S?qs=%2fha2pyFadugQa9kLSTjOANOnI3fkcVEqrtdF6rCwR7A%3d)
* [SPDT Slide Switch](https://www.mouser.com/ProductDetail/Apem/SLG12004?qs=sGAEpiMZZMtHXLepoqNyVZj8iNZPYfxP94UdjrRulT8%3d)
* Standard NPN Transistor 
  * like a [2N3904](https://www.mouser.com/ProductDetail/Micro-Commercial-Components-MCC/2N3904-AP?qs=sGAEpiMZZMshyDBzk1%2fWi9ZEmqgtVJcplR8O%252biehysw%3d) or a [PN2222](https://www.adafruit.com/product/756)
* Standard Diode
	* I used a 1N4007, which is overkill. Try a [1N4004](https://www.mouser.com/ProductDetail/Micro-Commercial-Components-MCC/1N4004-TP?qs=sGAEpiMZZMtbRapU8LlZD6eaMw5BOKGk29de1rdnNkQ%3d) instead.
* (2x) [1k$\Omega$ 1/8W Resistors](https://www.mouser.com/ProductDetail/KOA-Speer/MF1-4DCT26A1001F?qs=sGAEpiMZZMu61qfTUdNhGxE3xHQkZiMCe0TL9ww16FNI3zbwuNrkwg%3d%3d)
* (4x) [\#2-56 1/4" Long Machine Screws](https://www.mouser.com/ProductDetail/Keystone-Electronics/9355?qs=sGAEpiMZZMtFmYSM%2fWUJwjMM2jkmYE8Tx%252bQL1CF2e4w%3d)
* Rubber Band
* Small, insulated wire 
	* preferably single conductor because it's easier to solder to the protoboard

As of this writing (9/2018), the total cost of these parts is roughly $45. This isn't accounting for the cost of 3D printing. Obviously, you can try out different parts, but these are the specific ones I used that worked well.

***
### 3D printing
The punty level is comprised of a top and bottom half that are connected via a hinge and held together by a rubber band wrapped around a tab. The idea is that the top half will hold the electronics (Feather, accelerometer, battery and switch), while the bottom holds the piezo speaker. These pieces then close onto the pipe or punty and are secured by the rubber band. The cutout for the pipe/punty is made for most standard sizes. 3D printing this part is not terribly tricky, but it is important to use supports for the "stalks" on the top half that will hold the Feather. If you don't do this they will be pretty ugly looking and the Feather and battery might not fit correctly. For my prints I used the following print settings on a [Monoprice Select Mini V2 printer](https://www.monoprice.com/product?p_id=15365):  
* 0.1mm layer height
* 40% infill density
* 3 gradual infill steps
* 0.3mm wall width
* 75$^{\circ}$ support overhang angle
* Raft build plate adhesion

On my small printer, this took about 15hrs to print, but on a bigger/better machine it'll be much faster. After the print, you might need to use an Exacto knife to clean up the edges and remove the support, but there aren't and tight tolerances. Make sure that you pick out a fun color!

***
### Programming the Feather
Using the Adafruit Feather and accelerometer is very easy since both have nice Arduino libraries that you can install without too much hassle. Here are several guides that will get you going:
* [Basic Arduino IDE Setup Guide](https://learn.adafruit.com/lesson-0-getting-started?view=all#overview)
* [How to use the Adafruit Feather with the Arduino IDE](https://learn.adafruit.com/adafruit-feather-32u4-basic-proto/arduino-ide-setup)
* [How to install a library for the Arduino IDE](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use)

After you have the Feather connected and successfully have run the Blink example, you will need the [accelerometer library](https://learn.adafruit.com/adafruit-mma8451-accelerometer-breakout/wiring-and-test#download-adafruit-mma8451-4-4) and the [MovingAverage library](https://github.com/sofian/MovingAverage) (for smoothing the noisy accelerometer output). Both are easily installed using the guide above. Once this is done, you just have to open the punty_level.ino file with the Arduino IDE and upload it to the Feather. 

***
### Arduino Code
The code for the punty level is fairly straightforward. At the top, there are several declared variables that you might want to change.  The first is the ```tones``` array:
```C++
int tones[] = {200, 220, 240, 260, 280, 380, 400, 420, 440, 460};
```
This array contains the tones that the level will play from lowest to highest (tilted below horizon most to tilted above most) in Hertz. If you change the number of items in this array, your punty level will have finer angle resolution. The downside to this is that it might be so sensitive that you'll jump between tones a lot, leading to a cacophony. In my experience, 10 tones seems to work quite well. 

The other variable that you might want to change is ```zeroSpace```.
```C
int zeroSpace = 5;
```
This integer is the half angle range near horizontal where the level won't make any noise. So for a value of 5, which is default, if the level is 5$^{\circ}$ above or below the horizon, the level is silent. At all other angles, the scaling between angle and tone is linear. 

In order to know the angle the level is at the accelerometer output must be converted. The output from the MMA8451 ranges from -4000 (pointing down) to +4000 (pointing up), so the code converts from this raw value to degrees with

$\hspace{35mm}\theta(\text{deg}) = (\text{val}+4000)\frac{180}{8000}$.

Then this angle is matched to the ```tones``` array, excluding the ```zeroSpace``` area. 

The output from the accelerometer can be noisy, especially when the pipe/punty is being rotated, so the raw value from the MMA8451 is filtered with the MovingAverage library. I have set the $\alpha$ parameter for the moving average to 0.08, which seems to work really well. If you want to play with this parameter or understand it more check out [this Wikipedia article](https://en.wikipedia.org/wiki/Moving_average).
