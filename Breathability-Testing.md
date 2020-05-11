Since we began testing the [filtration performance of different materials](https://sites.google.com/view/material-filter-testing/home), one question that has come up is breathability.  How much effort is required to breath through the material?  If the material is very good at blocking particles, if it is too difficult to breath through that is makes it not useful.

The approximate basis for our test setup was [this paper](https://pubs.acs.org/doi/10.1021/acsnano.0c03252).  However, with several simplifications because we could find a stable particle generator that didn't saturate our [particle counter](https://github.com/jcl5m1/ventilator/wiki/Material-Filter-Testing).  We also didn't have large sample of all materials that were flat can could be wrapped over a large port. 

Below is a schematic of our breathability test setup:

<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability.jpg?raw=true">

The simplifications are:
1. We couldn't find a regulatable particle generator.  The fog machine, and humidifier both trigger oversaturation of our particle counter.  So, we just used ambient air on the intake.  
2. Our particle counter uses a small pump to pull air into the sampling chamber, but when we had the particular counter on the negative pressure side of the filter, it was giving us erratic readings.  Likely, the pump in the particle counter was not strong enough to overcome the negative pressure and possible air was being pulled backwards through the sampling chamber.  So, we decided to separate breathability from our existing particular filter results at 3L/min of flow. 
3. The reference paper uses sampling area of ~59cm^2.  However, we didn't have large flat samples of all of our materials and pre-formed masks are hard to flatten without creating wrinkles that would create leaks. So, our sampling area is 20mm in diameter, which is approximately 3.14cm^2.  A smaller area will requires higher negative pressures to achieve the target flow rate.   However, it is our current opinion is that this should still lead to valid relative breathability results when comparing against different materials.  3M N95 mask are included as a reference.  This smaller area allowed us to be more consistent with clamping treatment, the amount of surface area engaged, and minimized leakage due to inconsistence sample holding.
4. Our target flow rate was 90L/min, which 3.17 ft^3/min also from the reference.  Which is comparable to a strong breath.

Here is a picture of the test fixture tasking a sample.  Here's a [video of the sampling process](https://youtu.be/tNbZ7Z9Q-W4).
[<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_setup.jpg?raw=true">](https://youtu.be/tNbZ7Z9Q-W4)

# Parts

* The controller is an [Arduino Nano](https://www.amazon.com/Arduino-Board-ATmega328P-Without-Compatible/dp/B07XVYBR9Y/ref=sr_1_2_sspa?dchild=1&keywords=arduino+nano&qid=1589154997&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExQTY1VklHODlFNzM5JmVuY3J5cHRlZElkPUEwNjAwNjQ4MlVBRFdHRjFOR0ZHTiZlbmNyeXB0ZWRBZElkPUEwMDE0MzA0Mk83NDlPMzVJMFZaTSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)
* the blower from an old [Respironics CPAP](https://serfinitymedical.com/products/respironics-blower-kit-bipap-remstar-2-xx-respironics-1080758_b-993321?variant=30879544148043&gclid=Cj0KCQjwzN71BRCOARIsAF8pjfjRqzVly3BWRmaxTvL_2EEdJCx3jxcQQ6nVmQ5KwOqb8YQy6sAkVlsaAiD-EALw_wcB) that I had.  It possible to used CPAPson [eBay for around $80](https://www.ebay.com/itm/RESPIRONICS-REMstar-Plus-M-Series-Heated-Humidifier-Sleep-aid-1022334/124180934674?hash=item1ce9c2b012:g:LHoAAOSwnP1etfuq) or just a similar blower for around [$30 on Alibaba](https://www.alibaba.com/showroom/cpap-blower.html).  My blower could be controlled using a standard hobby brushless DC ESC [like this one](https://www.amazon.com/Brushless-Electric-Controller-Skywalker-Helicopter/dp/B07CB9Z8S4/ref=sr_1_1?dchild=1&keywords=BLDC+ESC&qid=1589155479&refinements=p_85%3A2470955011&rnid=2470954011&rps=1&sr=8-1), but I think many would work. 
* the flow sensor is a [Sensirion SFM3200](https://www.sensirion.com/en/flow-sensors/mass-flow-meters-for-high-precise-measurement-of-gases/flow-sensor-sfm3200-for-a-superior-performance-at-low-flows/) and is a fairly easy to use 5V I2C device.  You can get this from Arrow or Digikey.
* pressure sensor is an [MS5611 24-bit barometric sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=MS5611-01BA03&DocType=Data+Sheet&DocLang=English).  This is a 3.3v I2C device.
* The display is a [4 row LCD Display](https://www.amazon.com/gp/product/B07TXBV8MS/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) also very easy to interface with over I2C.
* I used a variable [DC power supply](https://www.amazon.com/gp/product/B07QVXYBDC/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) set at 16v volts to give the blower motor plenty of power.  Note, the Arduino Nano's voltage regulator has a maximum of 16v, so if you set the output voltage too high. You may break your Nano onboard regulator.
* As a button, I used a [long lever switch](https://www.amazon.com/gp/product/B00H53DZE8/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) because they are easy to press.
* The sample ring clamp uses a medium sized [spring work clamp](https://www.amazon.com/gp/product/B0109K8F3O/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* the remaining parts are [3D printable](https://a360.co/2YXo8JX).  This is the main body and the ring clamp part1 and part2 and bolt flange.

# Circuit Design

I use an online tool called EasyEDA to create my circuits.  [Here is the link to this project](https://easyeda.com/jcl5m1/breahtability_controller).   Since we have couple of 5V I2C devices (LCD display, and flow sensor) and a 3.3V I2C device (baro sensor) we need several I2C SDA/SCL pins, 5V, 3.3V, and ground connections.  There's also connection for the button, and the blower ESC.

<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_circuit.png?raw=true">

It's a relatively simple circuit just with lots of connections.  I created a PCB since I have a [small mill](https://www.bantamtools.com/machines/basic-desktop-pcb-milling-machine), but this is very optional.  Though even with the PCB, it's still looks a bit messy with all the wires.
<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_pcb.png?raw=true" max-height=300>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_pcb_assembly.jpg?raw=true" max-height=300>
</td></tr>
</table>

# 3D printable parts

Here's a link to [downloadable files for the parts](https://a360.co/2YXo8JX).

<img =src"https://github.com/jcl5m1/ventilator/blob/master/images/breathability/breathability_3D_parts.png?raw=true">

The main chamber is attached to the intake of the blower and liberal amount of hot glue to ensure and air-tight bond. The pressure sensor is also hot-glued into place in bottom port, covering the hole.  The bolt flange is assembled as 4 pieces that sit around the intake port

<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/main_chamber.jpg?raw=true" max-height=500>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/top_view.jpg?raw=true" max-height=500>
</td></tr>
</table>

A spring clamp (with the rubber tips removed) is used with the ring clamp parts to help secure the sample around the intake port with repeatable pressure around the rim.  The bottom part of the clamp has grooves to center the clamps on the round bolts heads on the bolt flange.  This helps self-center the ring over the intake port when you can't see it though the material sample.

<table border=0>
<tr><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/clamp_open.jpg?raw=true" max-height=500>
</td><td>
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability/clamped.jpg?raw=true" max-height=500>
</td></tr>
</table>
