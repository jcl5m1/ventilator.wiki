![backpack](https://github.com/jcl5m1/ventilator/blob/master/images/PAPR_backpack%202.jpg?raw=true)

Building a DIY ventilator is fairly controversial and carries a much higher risk to yourself, the patient, and others around you.  The parts for the project also work as a reasonable Powered Air Purifying Respirator (PAPR).  This is a much less risky project and PAPRs will likely also be in extremely short supply for caregivers.  You may be able to save many more lives by building a PAPR that protects a caregiver than a mediocre ventilator for a patient.

For details on the base build, [see the main page](https://github.com/jcl5m1/ventilator).  The software and hardware are currently the same with the exceptions below:
## Face Protection

A PAPR should have protection of the mouth and nose, so a [full face CPAP mask](https://www.amazon.com/Resmed-AirFit-Frame-System-Cushion/dp/B07C9MR5RS/ref=sr_1_1_sspa?crid=1WRWI7KLVQA3N&dchild=1&keywords=airfit+f20&qid=1584668231&sprefix=airfit%2Caps%2C210&sr=8-1-spons&psc=1&smid=A259WN8J4HIVH5&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExVFpXTlQ2OTgyQzhNJmVuY3J5cHRlZElkPUEwMzQwNzQ2M0lNRTlWUlhRVFhCTiZlbmNyeXB0ZWRBZElkPUEwODAyMjIyODUzVUEzMzZWSzZPJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==) is one solution.  It also requires protection of the eyes.  Swimming googles are an option that provide an airtight seal.  I use prescription glasses so I ordered a pair of [prescription swimming goggles](https://www.amazon.com/gp/product/B019O6KTS8/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). To protect against projectile liquids, a [face shield](https://www.amazon.com/gp/product/B007JZ1QQQ/ref=ppx_yo_dt_b_search_asin_image?ie=UTF8&psc=1) is highly advised.  The pump, filter, and battery can be placed into a backpack to make the unit mobile.

![PAPR facemask](https://github.com/jcl5m1/ventilator/blob/master/images/wearing%20papr%20backpack%201.jpg?raw=true) ![PAPR backpack](https://github.com/jcl5m1/ventilator/blob/master/images/wearing%20papr%20backpack%202.jpg?raw=true)

 A [full hood](https://www.amazon.com/North-Primair-Assembly-Tyvek-Pa111/dp/B00197MSXU/ref=sr_1_5?dchild=1&keywords=papr+hood&qid=1584669760&sr=8-5) is likely better than the above setup since it will be safer to clean without run off getting into your mouth and eyes as you take it off.  All the cracks and crannies around the mask and goggles could trap droplets of virus.  I don't happen to have a hood since buying one now would compete for the same supplies that healthcare workers need.

![hood](https://m.media-amazon.com/images/I/71qbP11ifaL._AC_UL320_ML3_.jpg)

## Filter adapters

To filter the ambient air, requires attaching a filter to the pump intake.

This is an adapter plate for a [NATO 40mm gas mask filter cartridge](https://www.amazon.com/MIRA-Cartridge-Respiratory-Protection-Filter/dp/B07L38TYSF/ref=sr_1_2?keywords=40mm+gas+mask+filters&qid=1584418565&sr=8-2).  These filters are available with [CBRN](https://en.wikipedia.org/wiki/CBRN_defense) ratings which are needed for viral and bacterial defense similar to those [approved by the CDC/NIOSH](https://www.cdc.gov/niosh/npptl/standardsdev/cbrn/papr/default.html). Download [[3D model]](https://github.com/jcl5m1/ventilator/blob/master/3dmodels/NATO_40mm_adapter.stl) [[Fusion 360 link]](https://a360.co/3914gXs)

![NATO Apart](https://github.com/jcl5m1/ventilator/blob/master/images/NATO_apart.jpg?raw=true) ![NATO attached](https://github.com/jcl5m1/ventilator/blob/master/images/NATO_attached.jpg?raw=true)

This is an adapter plate for a [3M P100 or N95 face mask filter cartridge](https://www.amazon.com/3M-50051138464658-Cartridge-Filter-Organic/dp/B07571LR2K/ref=sr_1_2?crid=36AKE548EW15U&keywords=3m+p100+cartridge&qid=1584418326&sprefix=3m+p100+cartrige%2Caps%2C202&sr=8-2).  This are more readily available than the above filters. Download [[3D model]](https://github.com/jcl5m1/ventilator/blob/master/3dmodels/3M_filter_adapter.stl) [[Fusion 360 link]](https://a360.co/2QnQQOU)

![3M Apart](https://github.com/jcl5m1/ventilator/blob/master/images/3m_apart.jpg?raw=true) ![3M attached](https://github.com/jcl5m1/ventilator/blob/master/images/3m_attached.jpg?raw=true)

## The Wrapping

Attaching the filter adapter to the blower easily in a way the minimizes air leakage is a bit tricky.  An approach I found that seems decent is a step I call "the wrapping".  Bundle the ESC and the Arduino around the intake of the blower. You will be squeezing the electronics between the blower and the adapter.  So, spread things out and don't overlap parts. The Arduino Nano has a reset button.  make sure that there will enough space that the button is not going to be pressed when the adapter is pressed on.

Use hot glue around the outside rim of the blower intake.  Make sure not to get glue into blower, otherwise it will jam the blower. You press the adapter down on the blower aligning the intake and the circular opening on the adapter. The hotglue will create an airtight seal between the blower and the adapter.  Check to make sure glue hasn't been squeezed into the blower intake.  Use a tool to scrape out excess glue from the intake area.  I'd recommend try a little glue at first to just get used to how things will assemble. Then pull it apart and doing again with more glue to ensure an air right seal is formed.  If you put too much glue the first time and you mess up the assembly, it'll be very difficult to get apart again.

![glue](https://github.com/jcl5m1/ventilator/blob/master/images/hotglue2.jpg?raw=true) 

You should power the blower and Arduino up to make sure everything is still working before doing the next step.  Debugging issues afterwards may be difficult.  Now take a new-ish roll of electrical tape, and begin wrapping tape around the entire pump crossing over the rim of the adapter.  Use a crossing pattern as if you are wrapping a ball of twine, covering gaps and openings as you go.  The goal is to try to create an airtight seal around the entire device with the exception of the blower output and the wires. Keep the electrical tape taught as you go, and it will conform and stretch, creating good air seal.  
![wrapping](https://github.com/jcl5m1/ventilator/blob/master/images/wrapping.jpg?raw=true)

Don't be shy with the tape.  I used about half a role to make sure I covered any gaps.  Keep going until you've covered all the gaps.  In the end you should have a reasonably air tight ball (right).

![wrapped](https://github.com/jcl5m1/ventilator/blob/master/images/wrapped.jpg?raw=true)

Now you can attach the filter and the battery, and you have a functional filtered air pump.  Just attach the hose, and put it in a backpack.

![assembly](https://github.com/jcl5m1/ventilator/blob/master/images/pump%20assembly.jpg?raw=true)
