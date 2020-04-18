# _Edit in progress_

### We got a particle counter!
We our hands on a Fluke 985 Particle Counter, which is a re-branded version of the MetOne HHPC+ Handheld Air particle counter used by hospitals and clean room to evaluate clean room performance.  It is a 6-channel filter that simultaneously measures particle detection of 0.3um, 0.5um, 1um, 2um, 5um, and 10um particles.

"Particles in a bio-aerosol are generally 0.3um to 100um in diameter.  However, the respirable size fraction of 1-10um is of primary concern." [reference](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7094991/) 

#### The setup:
<link rel="stylesheet" type="text/css" media="all" href="https://raw.githubusercontent.com/jcl5m1/ventilator/master/images/layout.css" />
<img src="https://github.com/jcl5m1/ventilator/blob/master/images/filter_images/Setup.jpg" alt="The filter material testing setup." width="235"/> <img src="https://github.com/jcl5m1/ventilator/blob/master/images/filter_images/Particle_Counter_CloseUp.jpg" alt="The filter material testing setup." width="235"/> <img src="https://github.com/jcl5m1/ventilator/blob/master/images/filter_images/Zero_Count_Filter.jpg" alt="Zero count filter." width="235"/>

### Methodology & Caveats
* Each sample was gathered using  2 cycles of 2L measurements.  The meter reports Count/L for each of the 6 sizes.
* The meter was last calibrated on 2016-06-24.  And the zero count filter was checked at the beginning of each session. We don't have the ability to re-calibrate the meter ourselves.
* An ambient air measurement with no filter was taken before and after each material sample.  The average of the before and after samples are used as the baseline to compare the filter measurement.  The ambient air quality fluctuated during the process, and this was used to help normalize the readings. 
* The inlet of the meter was covered the material sample, and secured with several turns of a rubber band, which held each sample tightly given the lip around the inlet adapter.

### Context
[OSHA states](http://blog.ohdusa.com/new-guidance-on-osha-1910.134):
> N95 respirators provide the lowest level of acceptable protection against COVID-19. Therefore, OSHA now recommends that employers supply healthcare personnel who provide direct care to patients with known or suspected coronavirus with other respirators that provide higher protection than N95s. This includes N99 or N100 filtering facepieces, reusable elastomeric respirators with appropriate filters or cartridges, or powered air purifying respirators (PAPR).

### Here are our quick & dirty results
Material is ordered by filtering efficacy in the table.

![Filter Testing Table](https://github.com/jcl5m1/ventilator/blob/master/images/filter_images/Filter_Testing_Sheet_3.png?raw=true)

#### Notes
* According to [this source](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7094991/), it seems we care the most to filter out the 1-10 micro meter sized particles which the top 3 mask filters do well.
* Where the numbers are negative means the material is dirty and worsened the air quality.
* Every paper towel brand will surely perform differently. Unfortunately we no longer have the packaging of this particular paper towel.

![Filter materials](https://github.com/jcl5m1/ventilator/blob/master/images/filter_images/filter%20materials.png)