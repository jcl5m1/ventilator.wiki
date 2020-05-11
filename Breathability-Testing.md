Since we began testing the [filtration performance of different materials](https://sites.google.com/view/material-filter-testing/home), one question that has come up is breathability.  How much effort does it require to breathe through the material?  If the material is very good at blocking particles, but it is too difficult to breathe through, it makes the material makes not useful.  Breathability is the amount of negative pressure required to achieve a target air flow through the material.  Less pressure required means the material is easier to breathe through.

The basis for our test setup was [this paper](https://pubs.acs.org/doi/10.1021/acsnano.0c03252).  However, because we don't have access to the same equipment, we made a several simplifications.  We also didn't have large sample of all materials that were flat and could be consistently wrapped over a large intake port. 

For the auto-updated testing result, [please go to this page](https://sites.google.com/view/material-filter-testing/home).

Here is a picture of the test fixture taking a sample.  Here's a [video of the sampling process](https://youtu.be/tNbZ7Z9Q-W4).
[<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_setup.jpg?raw=true">](https://youtu.be/tNbZ7Z9Q-W4)

Below is a diagram of our breathability test setup:

<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability.jpg?raw=true">

The simplifications are:
1. We couldn't find a regulatable particle generator.  The fog machine and humidifier both trigger over-saturation of our [particle counter](https://github.com/jcl5m1/ventilator/wiki/Material-Filter-Testing). Our attempts to attenuate the amount of particles from these sources were very inconsistent, even in mixing chambers. So, we just used ambient household air on the intake.  
2. Our particle counter uses a small pump to pull air into the sampling chamber, but when we had the particular counter on the negative pressure side of the filter, it was giving us erratic readings.  Likely, the pump in the particle counter was not strong enough to overcome the negative pressure and possible air was being pulled backwards through the sampling chamber.  So, we decided to separate breathability from our existing particular filter results at 3L/min of flow. Ambient air samples are taken before and after each material sample.
3. The reference paper uses sampling area of ~59cm^2.  However, we didn't have large flat samples of all of our materials and pre-formed masks are hard to flatten without creating wrinkles that would create leaks. So, our sampling area is 20mm in diameter, which is approximately 3.14cm^2.  A smaller area will require higher negative pressures to achieve the target flow rate.   However, it is our current opinion that this should still lead to valid relative breathability results when comparing against different materials.  3M N95 mask are included as a reference.  This smaller area allowed us to be more consistent with clamping treatment, the amount of surface area engaged, and minimized leakage due to inconsistence sample holding.
4. Our target flow rate was 90L/min, which 3.17 ft^3/min also from the reference.  Which is comparable to a strong breath.

# Parts

* The controller is an [Arduino Nano](https://www.amazon.com/Arduino-Board-ATmega328P-Without-Compatible/dp/B07XVYBR9Y/ref=sr_1_2_sspa?dchild=1&keywords=arduino+nano&qid=1589154997&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExQTY1VklHODlFNzM5JmVuY3J5cHRlZElkPUEwNjAwNjQ4MlVBRFdHRjFOR0ZHTiZlbmNyeXB0ZWRBZElkPUEwMDE0MzA0Mk83NDlPMzVJMFZaTSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)
* the blower from an old [Respironics CPAP](https://serfinitymedical.com/products/respironics-blower-kit-bipap-remstar-2-xx-respironics-1080758_b-993321?variant=30879544148043&gclid=Cj0KCQjwzN71BRCOARIsAF8pjfjRqzVly3BWRmaxTvL_2EEdJCx3jxcQQ6nVmQ5KwOqb8YQy6sAkVlsaAiD-EALw_wcB) that I had.  It's possible to usd CPAPson [eBay for around $80](https://www.ebay.com/itm/RESPIRONICS-REMstar-Plus-M-Series-Heated-Humidifier-Sleep-aid-1022334/124180934674?hash=item1ce9c2b012:g:LHoAAOSwnP1etfuq) or just a similar blower for around [$30 on Alibaba](https://www.alibaba.com/showroom/cpap-blower.html).  My blower could be controlled using a standard hobby brushless DC ESC [like this one](https://www.amazon.com/Brushless-Electric-Controller-Skywalker-Helicopter/dp/B07CB9Z8S4/ref=sr_1_1?dchild=1&keywords=BLDC+ESC&qid=1589155479&refinements=p_85%3A2470955011&rnid=2470954011&rps=1&sr=8-1), but I think many would work. 
* the flow sensor is a [Sensirion SFM3200](https://www.sensirion.com/en/flow-sensors/mass-flow-meters-for-high-precise-measurement-of-gases/flow-sensor-sfm3200-for-a-superior-performance-at-low-flows/) and is a fairly easy to use 5V I2C device.  You can get this from Arrow or Digikey.
* pressure sensor is an [MS5611 24-bit barometric sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=MS5611-01BA03&DocType=Data+Sheet&DocLang=English).  This is a 3.3v I2C device.
* The display is a [4 row LCD Display](https://www.amazon.com/gp/product/B07TXBV8MS/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) also very easy to interface with over I2C.
* I used a variable [DC power supply](https://www.amazon.com/gp/product/B07QVXYBDC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) set at 16v volts to give the blower motor plenty of power.  Note, the Arduino Nano's voltage regulator has a maximum of 16v, so if you set the output voltage too high. You may break your Nano onboard regulator.
* As a button, I used a [long lever switch](https://www.amazon.com/gp/product/B00H53DZE8/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) because they are easy to press.
* The sample ring clamp uses a medium sized [spring work clamp](https://www.amazon.com/gp/product/B0109K8F3O/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* the remaining parts are [3D printable](https://a360.co/2YXo8JX).  This is the main body and the ring clamp part1 and part2 and bolt flange.
* This [manometer](https://www.amazon.com/gp/product/B07BDGWZLJ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) was used to help check the MS5611 was working correctly.  But once the sensors were verified to be aligned, this was no longer used.

# Circuit Design

I use an online tool called EasyEDA to create my circuits.  [Here is the link to this project](https://easyeda.com/jcl5m1/breahtability_controller).   Since we have couple of 5V I2C devices (LCD display, and flow sensor) and a 3.3V I2C device (baro sensor) we need several I2C SDA/SCL pins, 5V, 3.3V, and ground connections.  There's also connection for the button, and the blower ESC.

<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_circuit2.jpg?raw=true">

It's a relatively simple circuit just with lots of connections.  I created a PCB since I have a [small mill](https://www.bantamtools.com/machines/basic-desktop-pcb-milling-machine), but this is very optional.  Though even with the PCB, it's still looks a bit messy with all the wires.   It is helpful to use double-sided foam tape or [VHB tape[(https://www.amazon.com/3M-Scotch-5952-VHB-Tape/dp/B01BU7038A) to hold at the parts steady, and prevent damage/shorts from manipulating the wires and connectors too much.  Connectors are a common failure point of any electrical system.
<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_pcb.png?raw=true" max-height=300>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_pcb_assembly.jpg?raw=true" max-height=300>
</td></tr>
</table>

# 3D printable parts

Here's a link to [downloadable files](https://a360.co/2YXo8JX).
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_3D_parts.png?raw=true">

The main chamber is attached to the intake of the blower and liberal amount of hot glue to ensure and air-tight bond. The pressure sensor is also hot-glued into place in bottom port, covering the hole.  The top port with the threads was used to connect the manometer to verify the measurements from the pressure sensor.  This was sealed off after verification.  The bolt flange is assembled as 4 pieces that which surround the intake port.  This gives a clamping area to hold the material samples.

<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/main_chamber.jpg?raw=true" max-height=500>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/top_view.jpg?raw=true" max-height=500>
</td></tr>
</table>

The spring clamp (with the rubber tips removed) is used with the ring clamp parts to help secure the sample around the intake port with repeatable pressure around the rim.  The 3D printable parts have slots for the jaws of the clamp.  Then hot glue is used to hold everything in place.  The bottom part of the clamp has V-grooves that center on the rounded bolt heads on the flange.  This helps self-center the ring over the intake port when you can't see it under the material sample.  This improves repeatability and ease of clamping a sample with one hand.

<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/clamp_open.jpg?raw=true" max-height=500>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/clamped.jpg?raw=true" max-height=500>
</td></tr>
</table>

# Firmware

The firmware for the Arduino Nano is [located here](https://github.com/jcl5m1/ventilator/tree/master/breathability_control).   It initializes the flow sensor, the pressure sensor (zeroing on boot up), and the blower ESC.  Then, it switches over to measurement mode.  Pressing the lever switch cycles between target flow rates.  It is set to 0L/min, 34L/min, and 90L/min per the reference paper. It uses a very simple [PD control](https://en.wikipedia.org/wiki/PID_controller) loop to adjust the blower speed so that the measured flow rate will reach the target flow rate.  The LCD display shows the target flow, current measured flow, current pressure in the main chamber, and the whether the system has stabilized and is ready for a reading or if it is still adjusting the blower speed.

<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/init_screen.jpg?raw=true" max-height=500>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/adjusting.jpg?raw=true" max-height=500>
</td></tr>
</table>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/ready.jpg?raw=true">

Here's a [video of the sampling process](https://youtu.be/tNbZ7Z9Q-W4).  Once the motor speed stabilizes, it is ready to read the measured pressure required to reach the target flow rate.  A lower negative pressure means more effort is required to pull air through the sample material.  So the closer this number is to zero, the more "breathable" it is.  The pressure required for a 3M N95 mask is included in the results for reference.  The relative pressures are more meaningful than the absolute pressure measurements.

It only takes 3-4 seconds for it to adjust the blower speed and stabilize, making it fairly quick to sample multiple areas of the material, and switch materials.  The pressure is very quite a bit based on how tightly held the material is held, if there are wrinkles and seems in the sample area.  Even moving to different parts of the sample without any visual differences can result in 10% changes.  So how the mask fits on your face, and how much surface area is being used will greatly affect the breathability of a material. 

# Results - [link](https://sites.google.com/view/material-filter-testing/home)

We are continuously testing new materials as people send them to us, for the [auto-updated report please go to this site.](https://sites.google.com/view/material-filter-testing/home)