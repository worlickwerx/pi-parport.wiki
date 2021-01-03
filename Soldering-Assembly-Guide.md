Although the pi-parport board is easy for experienced folks to assemble, it can be quite challenging for novices to do.  Hopefully this more detailed walkthrough will make board assembly more doable, but we'll have to wait and see on that.

Recommended strategy at a glance:

1. Choose your solder
2. Prep-work on 26-pin connector
3. Reflow solder the surface-mount components
4. Hand-solder the through-hole components

## Required tools and materials at a glance

If you are a solder paste ninja, all you need is solder paste and conventional kitchen equipment.  The rest of us are going to need the assortment of general electronics hand-soldering tools.

Recommended personal protective equipment:

* Safety glasses
* Soldering fume extractor, can be a simple fan with activated carbon filter
* Cotton gloves
* Hair net

Required tools and materials:

* pi-parport PCB and BOM (of course)

* SMD:
    * Magnifying optics
    * Fine tip SMD tweezers
    * Solder paste syringe
    * Aluminium foil
    * Oven (even a conventional kitchen oven will do)

* Hand soldering:
    * Soldering iron, even a cheapo one will do
    * Soldering scour pad, even a cheapo damp paper towel will do, but a damp pure cellulose sponge or flux-coated brass wool is best
    * Solder (wire form factor)
    * Flux-coated copper braid desoldering wick
    * Flux

Optional tools, depends on needs:

* Diagonal cutter
* "Pin vise" hand drill
* 1/10 inch to 1/100 inch drill bits

## Choose your solder

This really depends on kinds of temperatures and chemicals you want to work with.  Chances are a novice will use different types of solder for the surface mount and through hole components.  Here's my main recommendations:

* 5 grams of solder paste will be plenty more quantity than you need if you're only doing the surface-mount components of a few boards.  With the limited shelf life of solder paste, you don't want to buy too much.

* Buying solder paste in a syringe form factor is most convenient for hand-application without stencils.

* Thermally stable solder paste that can be stored at room temperature is easier to work with.

* If you will be using your kitchen oven rather than a dedicated oven for reflow soldering, I would recommend a lead-free solder paste.

* Although low-temperature lead-free solder pastes are easier to work with, it may be harder to buy these in small quantity.  Bismuth-tin-silver is one low-temperature lead-free formulation that I have used.

* For hand-soldering the through-hole components, leaded solder is easiest for the novice to work with.

## Prep-work on 26-pin connector

* Recommended personal protective equipment: Safety glasses

* Potential tools: Diagonal cutter, "pin vise" hand drill, 1/10 inch to 1/100 inch drill bits

Not all 26-pin to DB25 cables are created equally.  Check the 26-pin end of your cable to see if one of the sockets are filled with epoxy or some other sort of plastic.  If it is, you will need to cut off the corresponding pin on the plug-side so that both connectors can be inserted fully.  Although you can use a small "pin vise" hand drill with an approximately 1/30 inch bit to drill out most of this filling, you will not be able to remove the filling behind the metal contact spring inside the socket.  So, although you will still get good electrical connection, you won't be able to insert the connectors to full depth.

[INSERT PHOTO]

## Reflow soldering

Reflow soldering is divided into three main steps.

1. Apply the solder paste to the board and populate the components
2. Bake the board
3. Remove excess solder with solder wick

### Apply the solder paste to the board and populate the components

* Recommended personal protective equipment: Safety glasses

* Required tools and materials: See SMD tools and materials list

* Have your BOM on hand so that you can match the proper components with their reference designator.

Precautions:

* Remember that these components are somewhat ESD-sensitive, so you want to take some measures to work in an ESD-safe space.  For the most part, this will simply be keeping parts in their ESD packaging, picking them up with tweezers, and avoiding touching the contacts.  Simply take some sane measures to avoid your body transferring up lots of static to your components, like making sure to sit still for a few seconds and touch a metal table edge after walking across a carpet (or any floor), etc.

* Also, remember that these small components are easy to loose if you're not careful.  For this reason, some folks recommend buying a few extra of the small passive components.  But if you really are careful, you really don't need to buy extras either.  You can take some measures to set up a small workspace where the components can't fly too far away if your grip slips, and it will be easier to search the small space for small components than a large space for small components.

* Solder paste is sensitive to atmospheric environmental effects.  For best results, even if you have "thermally stable" solder paste that can be stored at room temperature, you want to limit your time between first solder application and oven reflow to 1 hour.  You can do multiple reflows and paste applications if you'd otherwise exceed this time limit.  You might even consider wearing a face mask to prevent humidity from your breath from messing with your solder paste.  (There's still more things for me to learn about this particular dynamic.)

  But if you fail on this deadline... and if the solder falls flat and bridges pads like crazy, no worries.  Apply flux and try the reflow again.  The flux will work its magic on getting the solder to flow back to where it is supposed to go.  [LINK APPENDIX PHOTO]

At a glance:

1. Apply paste to the SOIC (1.27 millimeter) pads
2. Place the SOIC components
3. Apply paste to the SSOP (half millimeter) pads
4. Place the SSOP chip

For all of the SOIC (1.27 millimeter) surface-mount components, you can use your solder paste syringe to just deposit a small "blob" of solder paste.  The paste will be balled up, but think about applying the correct quantity so that it would thinly cover the pad well when the oven reflow causes it to spread out.  See the photo for an example of the correct amount to apply.  This has been verified from an actual build, though in the case of the EEPROM chip, you may want to use a little less than was depicted for better results.  Note that for all these components, the paste should be sticky enough to hold them in place so that you don't need to worry about them falling off if you turn the board sideways or upside down.

If you make mistakes with hand-applying solder paste, the best way to correct is to simply wipe off all solder paste with a paper towel in the proximate area and redo all the related connections.  For this reason, it is recommended to apply paste to all pads in close proximity before placing down any components on them.

However, for the SSOP (half millimeter) chip, you will need to use a different technique.  Your goal is to apply solder paste as thinly across the pads as possible, and just smear two lines across each side of the chip.  The paste should visible cover the area so that it appears "gray" without holes.  Use your makeshift solder spreader to assist, you can make this by folding up a small piece of aluminium foil, as shown in the photo.  The trick here is that even though the paste as-applied is bridge, during reflow, surface tension will work its magic to break up most of the bridges when the solder is attracted to the metals and repelled from the soldermask.

Keep in mind that the recommended quantity solder paste here will not be sticky enough to hold the SSOP chip onto the board if you turn the board sideways or upside down.  So, you want this to be the last surface-mount part you place on the board, after which you carefully handle the board to keep it horizontal.  You can apply a little more if you want to ensure that it stays in place when sideways and upside down, but keep in mind that any additional beyond this recommendation is excess solder that will have to be wicked away later.

[INSERT PHOTO]

### Bake the board

* Recommended personal protective equipment: Safety glasses

* If you have a kitchentop hood for that can be used for fume extraction, use it.

* Required tools: Oven (even a conventional kitchen oven will do), oven pan

* Materials: Aluminium foil

This part may seem daunting to the ill-equipped, but it's actually easy enough.  Consult your solder paste datasheet for the recommended soldering reflow profile, the main points to note are the reflow temperature (i.e. peak) and the maximum duration.  Typically the maximum duration is only a few minutes, and this can be rounded up to 5 minutes and get good results with conventional kitchen oven equipment.

1. Set your oven to the reflow temperature and warm it up.

2. Gently put your board in the oven, you don't want to mess up the alignment of your components.  Enable convect if you have it, if not, it will still work just fine.

3. Set the timer to the determined duration.

4. Gently remove the board from the oven when the timer expires.  Keep in mind the solder is molten when you take the board out of the oven, hence the recommendation for safety glasses.

5. Let cool for 10 minutes.

Why should this work well?  When you open the oven door, the oven cools down as the cool external air rushes in.  Then the oven needs to be warmed back up again, until it reaches reflow temperature.  Finally, when you take your board out of the oven, it cools down rapidly again.  That's how you get an at least decent reflow curve even with poor man's equipment.

### Remove excess solder with solder wick

* Recommended personal protective equipment: Safety glasses, soldering fume extractor

* Required tools and materials: See hand soldering tools and materials list

This part is fairly easy with low-temperature solders like tin-lead or bismuth-tin-silver.  With lead-free solder, you will have to pay careful attention to proper use of flux, or else you will not be able to remove any solder.

Visually check, with magnifying optics, your surface-mount components for solder bridges.  Note that you will not be able to use electrical continuity tests because the ESD protection diodes in the integrated circuits make it appear as if all signal pins are bridge together when powered off.  If you've applied your paste correctly, you should almost never get solder bridges around the SOIC components, but the SSOP chip will have a small number of solder bridges, in the range of 1-4.

Simply use your soldering iron and flux-coated solder wick to wick away the excess solder.  The existing solder will reflow and break the bridges.

Standard component protection precautions, do not hold the soldering iron down for more than 3 seconds, but if you fudge on that, absolutely no more than 5 seconds.  Well, come on, it's a rule of thumb, the point in hand is that if you can't get the solder to flow in a few seconds, there's something you're doing wrong that's preventing correct heat transfer and you should stop to prevent damage.  Perhaps more important, though, this precaution is also intended to protect the PCB itself: too much heat to the PCB can weaken the pad bonding and increase the risk of lifting pads, tearing traces, or damaging internal layers.

[INSERT PHOTO, BEFORE AND AFTER]

## Hand-solder the through-hole components

* Recommended personal protective equipment: Safety glasses, soldering fume extractor

* Required tools and materials: See hand soldering tools and materials list

This part is pretty straightforward, not much needs to be said here.  Your finished board should look like this.

[INSERT PHOTO]

There is already lots of information on hand-soldering elsewhere on the Internet and that's typically not as much a point of complications for novices, so we won't cover this in much detail for this guide.  However, I will put forward a few key points and some of my personal opinion.

* If you are using lead-free solder, the proper use of flux is critical.  Desoldering lead-free solder requires the application of additional flux, or else you will never be able to remove the solder.

* There's lots of dispute on whether you should wear gloves or not when doing soldering.  I'll put this point forward, wearing thin cotton gloves does not impair your fingering ability very much, and it provides at least some layer of protection, so long as your gloves stay dry.  So this works best in conjunction with a brass wool soldering scour pad rather than a wet sponge for cleaning the soldering iron.

* Depending on your hairstyle, it's also a good idea to wear a hair net to prevent stray hairs from getting stuck to the soldering iron tip.

## Solder paste ninjas only: through-hole reflow

If you do not want to hand-solder your through-hole connectors, you can instead use the through-hole reflow process.  This involves filling up your through-holes with solder paste.  There are many reasons why you need to be a "solder paste ninja" before attempting this process.

* You must ensure that you use a low-temperature solder paste because the PBT insulator plastic on most through-hole connectors cannot withstand lead-free reflow soldering tempearture.

* You must inject the solder paste into the through holes, which requires a syringe.

* You must pump out a relatively large quantity of solder paste compared to surface-mount work, and this is usually difficult when doing by hand with a syringe.

* You must work within time limits to get optimal effect.

* It is easy to dispense less than the ideal quantity of paste, but if you dispense too much and you get bridges, that can be very hard to clean up.

Nevertheless, if you take the challenge, here is my main recommendation.  Work as fast as you can, and make sure you fill up the through-holes completely and then have just a little bit more in so that there is a nice round meniscus on the opposite side of injection.  The side where you injected from, it is fine to have the paste wiped flat.  Absolutely make sure that there are no bridges in your paste, if there are, you must clean that up.  Then, bake.

Here are some before and after photos where I got good results.

[INSERT PHOTO]