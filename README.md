# Rigsby stage 2.0
![License](https://img.shields.io/github/license/cody-c-owen/rigsby-stage-2.0)

Design and fabrication of an open-source polariscope for ice thin section analysis.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/Rigsby%20stage%202.0%20v350%20%26%20v200.jpg" width="360" >
<img width="360" src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/Rigsby%20stage%202.0%20v350%20%26%20v200%20illuminated.jpg"></p>

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/Saromabetsu%20River%20mouth%20ice.gif" alt="Horizontal thin section of ice taken on 24 February 2024 from the Saromabetsu River mouth, viewed through crossed polarizers" width="720">
</p>
<p align="center"><b>Teaser:</b> Horizontal thin section of ice taken on 24 February 2024 from the Saromabetsu River mouth, rotated through crossed polarizers on a polariscope <a href="https://doi.org/10.5331/bgr.25R01">(Nomura et al., 2025)</a>.</p>

## 1. Introduction
Polariscopes for ice thin section analysis either require an infrastructure-level laboratory investment (e.g., [G50 fabric analyser](https://www.russellheadinstruments.com/)) or are custom-made by laboratory technicians for in-house use. Off-the-shelf solutions for budget-limited ice engineers and scientists are simply not available (please prove me wrong). The traditional device, generally referred to as a universal stage, has been called a Rigsby stage after the late glaciologist George P. Rigsby ([1915-2009](https://www.legacy.com/us/obituaries/sandiegouniontribune/name/george-rigsby-obituary?id=22332706)). In honor of Rigsby, I would like to call this open-source polariscope device the _Rigsby stage 2.0_.

This project describes the design and fabrication steps necessary to build your own polariscope for ice thin section analysis. The majority of the components can be fabricated by conventional FDM 3D printers using PLA or ABS filament. Components which are not 3D-printed are common in most countries and can be purchased at stores or online. Recommendations are given for these components.

## 2. Designs

### 2.1. Version-350
[Rigsby stage 2.0 version-350 (v350)](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Documentation/v350%20manual.md) is the larger design with nominal outer dimensions of 350 mm in length, width, and height. The stage is compatible with an acrylic specimen plate of 210 mm by 210 mm. The v350 is suitable for thin sections of 200 mm by 200 mm or smaller, compatible with ice cores from the Kovacs [Mark V](https://kovacsicedrillingequipment.com/product/mark-v-ice-coring-system/) Ice Coring System (140 mm diameter). The v350 requires print bed dimensions of at least 350 mm by 350 mm, which is typically much larger than conventional hobby 3D printers. The alternative for smaller printers is to split the components in your slicer software for printing, and then glue them together. The v350 costs roughly 550.00 EUR in total.

### 2.2. Version-200
[Rigsby stage 2.0 version-200 (v200)](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Documentation/v200%20manual.md) is the smaller design with nominal outer dimensions of 200 mm in length, width, and height. The stage is compatible with an acrylic specimen plate of 120 mm by 120 mm. The v200 is suitable for thin sections of 110 mm by 110 mm or smaller, compatible with ice cores from the Kovacs [Mark II](https://kovacsicedrillingequipment.com/product/mark-ii-ice-coring-system/) Ice Coring System (90 mm diameter). The v200 requires print bed dimensions of at least 200 mm by 200 mm, which is typical for most conventional hobby 3D printers. The v200 costs roughly 250.00 EUR in total.

## 3. Acknowledgements

I would like to give credit to the organizations that inspired, funded, or otherwise supported this esoteric hobby of mine:

* Delft University of Technology (TU Delft), [Department of Hydraulic Engineering](https://www.tudelft.nl/en/ceg/about-faculty/departments/hydraulic-engineering)
* Norwegian University of Science and Technology (NTNU), [Department of Civil and Environmental Engineering](https://www.ntnu.edu/ibm)
* Aalto University, [Unit of Marine and Arctic Technology](https://www.aalto.fi/en/marineandarctic)
* Hokkaido University, Institute of Low Temperature Science ([ILTS](https://www2.lowtem.hokudai.ac.jp/en/))
* [3BeePrinting B.V.](https://www.linkedin.com/company/3beeprinting/home/) (dissolved)

This project has received financial support from the Academy of Finland research project (348586) WindySea - Modelling engine to design, assess environmental impacts, and operate wind farms for ice-covered waters.

<img width="240" alt="image" src="https://github.com/user-attachments/assets/ef9cdd8d-0740-4cbf-9550-fae54354807b" />

This work was supported by TKI-Energy by the ‘Toeslag voor Topconsortia voor Kennis en Innovatie (TKI’s)’ of the Dutch Ministry of Economic Affairs and Climate Policy. (grant reference: TKITOE_WOZ_1906_TUD_SHIVER).

<img width="420" alt="image" src="https://github.com/user-attachments/assets/07ea2608-7f94-4663-bfdc-a9b79e6bfc40" />



## 4. References

Nomura, D., Akino, R., Hara, K., Kanna, N., Kunimatsu, K., Kuramoto, T., Kuroi, R., Kurosaki, Y., Kurosawa, N., Makabe, R., Matoba, S., Matsuda, R., Mori, N., Narusawa, M., Nosaka, Y., Numata, M., Obata, H., Ohnishi, F., Owen, C. C., … Zhan, L. (2025). Overview of the SLOPE2024 for sea ice biogeochemistry and physics in Saroma-ko Lagoon, Hokkaido, Japan. Bulletin of Glaciological Research, 43(0), 25R01. https://doi.org/10.5331/bgr.25R01

Owen, C. C. (2024). On ice mechanics in ice-induced vibrations. [Dissertation (TU Delft), Delft University of
Technology]. https://doi.org/10.4233/uuid:b8954e95-15d9-430d-b026-71f4cf99ef23

Owen, C. C., & Hendrikse, H. (2023). An initial study of interference coloration for quantifying the texture and fabric of ice. Cold Regions Science and Technology, 206, 103735. https://doi.org/10.1016/j.coldregions.2022.103735

Schulson, E. M., & Duval, P. (2009). Creep and fracture of ice. Cambridge University Press. https://doi.org/10.1017/CBO9780511581397

## 5. Repository contents

* [**/Documentation**](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Documentation) - Design, fabrication, purchase, assembly, and use manuals, as well as information on associated costs.

* [**/Hardware**](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Hardware) - Design files: CAD &rarr; STL &rarr; PROJECT &rarr; GCODE.

* [**/Images**](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Images) -  Images used for the `.md` files.

## 6. License information
<p xmlns:cc="http://creativecommons.org/ns#" >The Rigsby stage 2.0 is licensed under Creative Commons Attribution 4.0 International <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY 4.0 <img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""></a></p>

Best regards,

**Cody C. Owen**

![Description](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/fw%20ice%20thin%20section%20rotation.gif "Lab-grown freshwater ice thin section rotated between crossed polarizers")

<p align="center"><b>Outro:</b> Horizontal thin section of laboratory-grown freshwater ice made at NTNU, rotated between crossed polarizers on a classic Rigsby stage <a href="https://doi.org/10.1016/j.coldregions.2022.103735">(Owen and Hendrikse, 2023)</a>.</p>
