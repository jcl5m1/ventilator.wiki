Since we began testing the [filtration performance of different materials](https://sites.google.com/view/material-filter-testing/home), one question that has come up is breathability.  How much effort is required to breath through the material?  If the material is very good at blocking particles, if it is too difficult to breath through that is makes it not useful.

The approximate basis for our test setup was [this paper](https://pubs.acs.org/doi/10.1021/acsnano.0c03252).  However, with several simplifications because we could find a stable particle generator that didn't saturate our [particle counter](https://github.com/jcl5m1/ventilator/wiki/Material-Filter-Testing).  We also didn't have large sample of all materials that were flat can could be wrapped over a large port. 

Below is a schematic of our breathability test setup:

<img src="https://github.com/jcl5m1/ventilator/blob/master/images/breathability.jpg?raw=true">

The simplifications are:
1. We couldn't find a regulatable particle generator.  The fog machine, and humidifier both trigger oversaturation of our particle counter.  So, we just used ambient air on the intake.  
2. Our particle counter uses a small pump to pull air into the sampling chamber, but when we had the particular counter on the negative pressure side of the filter, it was giving us erratic readings.  Likely, the pump in the particle counter was not strong enough to overcome the negative pressure and possible air was being pulled backwards through the sampling chamber.  So, we decided to separate breathability from our existing particular filter results at 3L/min of flow. 
3. The reference paper uses sampling area of ~59cm^2.  However, we didn't have large flat samples of all of our materials and pre-formed masks are hard to flatten without creating wrinkles that would create leaks. So, our sampling area is 20mm in diameter, which is approximately 3.14cm^2.  A smaller area will requires higher negative pressures to achieve the target flow rate.   However, it is our current opinion is that this should still lead to valid relative breathability results when comparing against different materials.  3M N95 mask are included as a reference.  This smaller area allowed us to be more consistent with clamping treatment, the amount of surface area engaged, and minimized leakage due to inconsistence sample holding.
4. Our target flow rate was 90L/min, which 3.17 ft^3/min also from the reference.  Which is comparable to a strong breath.

Here is a picture of the test fixture tasking a sample.
<img src="https://lh3.googleusercontent.com/SsoOoJjVchM9aRj4eIVYMsJvjfwN1BHUdA06laQqp-rqFRa4atK08AyAHswjpS1Tmf6R7-F7EQG6K3JPhvBg1R-aQuE43Zso36eyOTd4v_rTWAOIbvbtb12U_RzbWzn5dOtWZ3xqhkvv_exjNz6YRdUCstxticz1qWG-55dx3J2q3wAnvu1RWBlBfQ92q5MZQlgzQ5oNx5XMbjflnu8d89VVo7c6GHoA5wwQMNc-QG7LSH8b71jPAnBSn56IWg0iGfB1PR0KAAFrO4CpNxbZMT5SQZ8Hf2ZUHZA6pgKuOgANCdNeivpOVjDZj-bdfkt_XutSGtkwoRseUGkH77rj7zzx4L_puJR1Tm5m5ny4ft3qumu4zlubjiEjiN1vXlrj6KsYsnDUN7PJS5Y-83fIOWLMvCtRmrXvwDE2mPY1e4LDVa3MneybpkSrOXBFTNZA8y-gha6D5ZVkJ1-MyY9nnc11Sa3EUmhCRCs24KIhCZdA90B4xkyN8g_NyGv_V0yOJ081mM1JyCuARjVzXFsFO4PGwSDmSHfSstg7kzlAVM7iC_1dvCKKv14omF_Kjm5iZvr8ZBFcIbxbV3pFezAApV9zsdkdIxjrXy0Md5AougkVnKxsw6ERegFmYAAnL9QmHur5_j4RoEoEqWN-PZOTc5faFvEPypswHoClp-y6Czhdf3t4Mje3SgbFhUm49ho=w1145-h859-no?authuser=0">

