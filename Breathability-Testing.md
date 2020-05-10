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
[<img src="https://lh3.googleusercontent.com/DMmBSagM1g2jiHng_br9gc8w1H7ZLo4jHL1ZpfV5ZkLrOtXFDvYzBfOdxkjBBqvlnd2StE80qxtvPjEPn9_94HhqlcCDHHNFaY8SMRG9HOxwgqxxPOkz9VrEL8yJFNYxpdi3COzX8Z2lT30CwGLDeUduCwshibAgeBoLLX6cOd49xOMPRu4Haccka24SA2C4pB0SdKZrMYutQ7py4GAbO5fBMyrqGH9pNqJvj-zM8KuDfTOb1W7k_Fj8ayCw04lYMyw6ri8KuAsrN0cry5FeEQLclVKSJF4aB4m2Tc_hp1-EqxUkkWZX1ew9s_VjU2vymBpqUpDol_uLtrtNcFTe2_sczA2ItbDGQgwanIgCgLO0yYJBaS4rqszWQxi5ZCjcP8sc0Eci2h2I8jbE6AoEShBroOkzhKXMKZTuaxQy8HKq4XJ2s5YDZudxFIbnd7zmjLOUGcch8faQRixcToTEnUc2ZdH5DJFbljlaur5f4qd35ZUZkEd92mFwfx-GKzUBUfBLt01yyWRdp_F6o-JuUKXmxsetDtl3PgWcNVlRlu5BQhGnx1j-esLCUMOVe6SlDwV-gkjcOH0rXEcuDAiyPZqcVKXlw9UJDAEyLfGrt4vMWfRPsmL5lYiCNbdc7WItHPFK8UiCqAVDyFjv1B0OSCT2-T2JtfTa7cSd--1Idye1DMl0rGjSUg3jzLrqd5M=w1145-h859-no?authuser=0">](https://youtu.be/tNbZ7Z9Q-W4)

# How it works

This uses an Arduino
