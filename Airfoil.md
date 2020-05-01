## Airfoil Selection

Very few people who build model airplanes would have a clue how to pick an airfoil for their design based on “real” airfoil data (real meaning empirically collected test results from the aerospace industry) and this includes the airfoil specifications displayed in RealFlight. This is further complicated because some data on real airfoils won't directly apply in the modeling realm, as data is collected off of much larger scales than the average model and while the airfoil can be scaled the air particles it is moving through can’t be. Most airfoils, however, will scale down comparatively. What this really means is that in comparison, if one airfoil is tested to stall sooner than another airfoil, then the stall speeds may be much different when scaled down but
both airfoils should still stall in the same order.

Most modelers have to learn from experience, knowing that the subtleties between one airfoil and another close to the same shape will make very small differences. So here I will review the basics on airfoil design and selection, sticking to generalities that are easy to observe. The attached image was borrowed from a Paraglider Design Handbook. I chose to include it specifically because it is fairly basic and without any extra info that most people don’t need.
Airfoil geometry can be summarized by just a few parameters. These are maximum thickness,maximum camber, position of max thickness, position of max camber, and leading edge radius.
A reasonable airfoil section can be made, given just these parameters.

Common airfoil design terms (simplified):

* Leading Edge ​ - the foremost edge of an airfoil section.

* Trailing Edge ​ - is its rear edge

* Chord ​ (or Chord Line) - is a straight line connecting the leading and trailing edges of the airfoil
and the value C represents its length.

* Mean or Camber Line - is the line defined by the vertical mid-point of the airfoil at every point
along the chord.

* Camber - while the calculation of Camber is more complicated than I want to get into, it can be
thought of as an average measurement of the distance between the Mean and the Chord lines
divided by the Chord.

![airfoil](https://github.com/Aeroclub-IITM/UAV/blob/master/images/airfoil.gif)

The most common families or groupings of airfoils are:Symmetrical – Top and bottom are exactly the same. This creates an airfoil without Camber,that also produces zero lift at a zero angle of attack. All other airfoils are cambered and will produce aerodynamic lift due to their shape moving through the air.

* Semi-Symmetrical ​ – Like the picture shown above, the top and bottom are similar but the airfoil
has a slight camber.

* Flat Bottom ​ – Very uncommon in RC models, airfoil bottom is flat from leading edge to trailing edge. This shape provides a fairly high camber and results in high lift, but can be structurally weak and hard to effectively use on models.

* Modified Flat Bottom ​ – Flat from main spar to trailing edge. This is actually a semi-symmetrical airfoil, but it’s the shape most people think of when you say flat-bottom. This shape increases the camber of the rear section of the airfoil moving the center of lift aft, giving more gentle stall characteristics.

* Under-cambered ​ – Mostly used on gliders (and WW I aircraft), the bottom closely matches the top with just some space in between. This shape produces the most lift of any airfoil, but also the most drag.

* Reflexed – The trailing edge turns up slightly causing the camber to change to negative toward the aft of the airfoil, giving a positive twist to the lift (positive to the front and negative to the rear). This type of airfoil commonly found on flying wings without a horizontal stabilizer.

It should be noted that airfoils which have the same basic shape within a family, will also have
common flight characteristics. Any differences between them will be small and on the order of
landing a little faster and not an immediate loop into the ground on take-off.