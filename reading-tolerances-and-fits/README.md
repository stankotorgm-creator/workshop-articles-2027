# Reading Tolerances and Fits on Mechanical Drawings

A drawing dimension such as 25 H7 specifies more than a nominal size of 25 mm. The letter and number describe how far the finished feature may differ from that nominal size. When a hole and a shaft are given together, for example 25 H7/g6, the notation also indicates what kind of assembly to expect. To inspect the parts, convert each designation into minimum and maximum permitted dimensions using the applicable tolerance tables.

![A cylindrical workpiece in a lathe chuck beside the machine tooling](photo-1.jpg)

*A cylindrical workpiece in a lathe chuck beside the machine tooling*

## Start with limits rather than abbreviations

A simple dimension can state its deviations directly:

- **25.000 mm with deviations +0.021 / 0.000 mm** means that the feature may measure from 25.000 to 25.021 mm.
- **25.000 mm with deviations −0.007 / −0.020 mm** means that the feature may measure from 24.980 to 24.993 mm.

The tolerance is the difference between the upper and lower limits. In the first example it is 0.021 mm; in the second it is 0.013 mm. Tolerance describes the width of the permitted range, while deviations describe where that range lies relative to the nominal dimension.

Always check the drawing units and the notes near the title block. Dimensions without individual tolerances are often controlled by a general tolerance note.

## Decode an ISO fit designation

In ISO 286 notation, an uppercase letter identifies an internal feature, usually a hole. A lowercase letter identifies an external feature, usually a shaft. The number is the tolerance grade: for the same nominal size range, a smaller grade number means a narrower tolerance.

| Element of 25 H7/g6 | Meaning |
| --- | --- |
| 25 | Nominal diameter, 25 mm |
| H7 | Hole tolerance designation |
| g6 | Shaft tolerance designation |
| H | The lower deviation of the hole is zero |

For nominal sizes above 18 mm and up to 30 mm, the standard values give the following limits:

| Feature | Minimum diameter | Maximum diameter |
| --- | --- | --- |
| 25 H7 hole | 25.000 mm | 25.021 mm |
| 25 g6 shaft | 24.980 mm | 24.993 mm |

Do not reuse these numerical deviations for every diameter. Look up the range that contains the nominal size, paying attention to the boundaries between ranges.

![An outside micrometer for checking external dimensions](photo-2.jpg)

*An outside micrometer for checking external dimensions*

## Determine the type of fit

Compare the largest and smallest possible parts, not just their nominal dimensions.

| Fit | Relationship between the limits | Typical use |
| --- | --- | --- |
| Clearance | The smallest hole is at least as large as the largest shaft | Components that slide or are assembled and removed easily |
| Interference | The smallest shaft is larger than the largest hole | Components joined by pressing or by heating and cooling |
| Transition | The permitted size ranges overlap | Locating components accurately while allowing assembly |

For the example above, the minimum clearance is **25.000 − 24.993 = 0.007 mm**. The maximum clearance is **25.021 − 24.980 = 0.041 mm**. Every pair within these limits therefore has clearance.

The hole-basis system is common: H holes are combined with different shaft designations to obtain different fits. A shaft-basis system keeps the shaft designation fixed and varies the hole.

## A small consistency check

The following Python example classifies a fit using limits already read from a table. Decimal values avoid unexpected binary floating-point comparisons at the boundaries.

~~~python
from decimal import Decimal

def classify_fit(hole_min, hole_max, shaft_min, shaft_max):
    h_min, h_max, s_min, s_max = map(
        Decimal, (hole_min, hole_max, shaft_min, shaft_max)
    )
    if h_min > h_max or s_min > s_max:
        raise ValueError("The minimum limit exceeds the maximum limit")

    min_clearance = h_min - s_max
    max_clearance = h_max - s_min

    if min_clearance >= 0:
        kind = "clearance"
    elif max_clearance < 0:
        kind = "interference"
    else:
        kind = "transition"
    return kind, min_clearance, max_clearance

print(classify_fit("25.000", "25.021", "24.980", "24.993"))
~~~

If this check is added to an inspection application, store the drawing revision together with the limits. Otherwise, a valid measurement can be rejected because the program compares it with an older drawing.

![Round steel stock during preparation on a band saw](photo-3.jpg)

*Round steel stock during preparation on a band saw*

## Check geometry as well as size

A shaft can be within its diameter limits at one location and still be tapered, oval, or bent. Measure in several axial positions and in perpendicular directions. Clean the part and the instrument first, and allow a warm part to cool before taking a final reading.

Separate symbols on the drawing may control straightness, cylindricity, position, or runout. Surface roughness is also a separate requirement. A correct diameter does not demonstrate that these other requirements are satisfied.

Choose a measuring instrument with suitable resolution and uncertainty. A general-purpose caliper may be adequate for a rough bracket, whereas a shaft with a tolerance of only a few hundredths of a millimetre will often require a micrometer or a dedicated gauge.

Before releasing a part, read the dimension, locate its tolerance limits, identify the mating feature, and check any geometric and surface requirements. For further reference, the [Stankotorg directory of engineering standards](https://stankotorg.ru/spravochnik-gosty.htm) lists standards used in mechanical engineering and technical drawings. The page is in Russian.

---

Andrey Kamyshenko · Updated 1 January 2027
