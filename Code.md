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