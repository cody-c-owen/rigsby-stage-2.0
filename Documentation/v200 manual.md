# Rigsby stage 2.0 v200 manual

> [!WARNING]
> :construction:*This document is under construction!*:construction:

## 1. Introduction

The Rigsby stage 2.0 version-200 (v200) is an open-source polariscope design intended for ice thin section analysis. I hope that this design provides budget-limited ice scientists and engineers the means to build their own polariscope for ice thin section analysis. Let's define some terms.

A polariscope is a device to view a thin section of ice in transmitted polarized light for the purpose of microstructural analysis. The light can be:
* crossed-polarized (orthogonal/perpendicular polarizer orientations)
* plane-polarized (parallel polarizer orientations)
* circular-polarized (orthogonal polarizer orientations with a wave-plate between the polarizers).

<p align="center">
<img width="240" src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/SLOPE24StR02%20orthogonal.gif">
<img width="240" src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/SLOPE24StR02%20parallel.gif">
<img width="240" src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/SLOPE24StR02%20waveplate.gif">
</p>

A polarizer is generally a plastic film or sheet with specific properties that filters light into a certain orientation. A common example is sunglasses, which circularly polarize light to reduce glare and brightness. A wave-plate is a material with a known birefringence which can be used to enhance the color contrast in the transmitted light system. A thin section of ice is simply a thin slice of ice, typically 2 mm or thinner (the sweet spot for analyzing most ice types is 0.5-1.0 mm) ([Owen and Hendrikse, 2023](https://www.sciencedirect.com/science/article/pii/S0165232X22002543?via%3Dihub)). Ice often consists of many crystals, or grains, and is referred to as polycrystalline[^1]. Microstructural analysis refers to the identification and quantification of the ice type based on two parts:
* texture: grain size and shape
* fabric: crystallographic axes of each grain (_c_-axis and _a_-axis)

Only very rigorous, well-funded scientists care about the _a_-axis of each grain in their sample, which can be determined with complicated processes such as surface etching or electron backscatter diffraction ([Schulson and Duval, 2009](
https://doi.org/10.1017/CBO9780511581397)). We are but poor, simple ice scientists and engineers, so we only focus on the _c_-axis of each grain, which is perpendicular to the dominant growth direction in sea and freshwater ice, and tells us something about the deformation and strength properties of the grain. 

To determine the _c_-axis of each grain, we inspect each grain and rotate the specimen relative to the polarizers. With this information, we can map the _c_-axis orientations relative to the polarizers and to each other. This is already more than what most studies include, and I do not blame them. Preparing ice thin sections and analyzing each grain in freezing conditions is not exactly the most pleasant experience. But hopefully, the Rigsby stage 2.0 can help make that experience faster and easier in your ice laboratory (or maybe even in the field!). 

[^1]: A certain kind of exception can be found in quiescent bodies of freshwater like ponds and [lakes](http://lakeice.squarespace.com/grain-size/;jsessionid=2109B3A624A2AD15CFCD4B68AB8ABA04.v5-web019), where the calm surface in freezing conditions permits the growth of grains which are larger than the ice sample itself; i.e., a single grain can be larger than the thin section. Analyzing a single grain can be an almost trivial process, so let's assume that our ice specimens are polycrystalline and consist of many grains.

## 2. Description

### 2.1. Overview

The [v200](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/rigsby%20stage%202.0%20v200%20Drawing.pdf) is in essence a table with four legs and four levels. 

![](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20Drawing-1.jpg)

The levels in order from bottom to top:
* First level is a support for the *light source*.
* Second level is a support for the first *polarizer source*.
* Third level is a support for the *ice source*.
* Fourth level is a support for the second *polarizer source*.

When assembled, the light system goes something like this: 

* crossed- or parallel-polarized system: light source &rarr; first polarizer &rarr; ice specimen &rarr; second polarizer &rarr; viewer (camera or your beautiful eyes)
* circular-polarized system: light source &rarr; first polarizer &rarr; ice specimen &rarr; wave-plate &rarr; second polarizer &rarr; viewer.

What makes the v200 especially useful is the ability to rotate the polarizers relative to a stationary ice specimen. This is performed with the *gear shaft* which you can turn by hand, which rotates a *gear small* on each of the *polarizer source* levels, which in turn rotates a *gear big*, upon which is the polarizer. The polarizer sheet ([Section 4.3](#43-polarizers)) is sandwiched between two acrylic plates ([Section 4.2.1](#421-polarizer-plates)) which support and protect the sheet. The *ice source* level has a hole with lip for an acrylic plate of 120 mm by 120 mm areal dimensions, which is used to support the ice specimen ([Section 4.2.2](#422-ice-specimen-plates)). The *light source* level is designed to accommodate a light source of some kind ([Section 4.1](#41-light-source)).

### 2.2. Gear system

The gear system was designed with simplicity and 3D-print fabrication limitations in mind. On each of the *polarizer source* levels is a *gear small* and *gear big*. A *gear shaft* runs through both *gear small* components and is used to rotate them synchronously. 

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/v200%20gear%20system.jpg" width="360" >

All gears are type spur and were designed based on this [YouTube video](https://www.youtube.com/watch?v=B8A_11o7QZ0). The design was made in Autodesk&#x00AE; Fusion following these steps:
1. In Fusion, go to Utilities tab (1), go to Add-ins (2), go to Add-ins tab, select Python SpurGear (3), click Run (4):

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/v350%20spur%20gear%20step%201.jpg" width="720" >

2. The following appears on the righthand side of the screen:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/v350%20spur%20gear%20step%202.jpg" width="240" >

3. Choose the following settings:

| Configuration      | v200 gear big         | v200 gear small         |
| ------------------ | --------------------- | ----------------------- |
| Standard           | Metric                | Metric                  |
| Pressure Angle     | 20 deg                | 20 deg                  |
| Module             | 1                     | 1                       |
| Number of Teeth    | 190                   | 19                      |
| Backlash           | 0.15 mm               | 0.15 mm                 |
| Root Fillet Radius | 0.5 mm                | 0.5 mm                  |
| Gear Thickness     | 12 mm                 | 12 mm                   |
| Hole Diameter      | 0 mm                  | 0 mm                    |
| Pitch Diameter     | 190 mm                | 19 mm                   |

When the correct settings are selected, the Pitch Diameter should display the correct value at the bottom of the table. There is a 10:1 ratio between the *gear big* and the *gear small*. This means that there are 10 times as many teeth on the *gear big* as there are on the *gear small*. For simplicity of design for the v200, with the *polarizer plate* (acrylic circular plate) having a diameter of 170 mm, the pitch diameter is chosen as 190 mm, and the number of teeth as 190 for *gear big*. This means that the *gear small* has a pitch diameter of 19 mm, and 19 teeth. They are spaced with the pitch diameters coincident or tangential, meaning there is a distance of 19/2+190/2=104.5 mm between centers of the gears.

All other changes made to the spur gears for the designs were performed in Autodesk&#x00AE; Fusion and can be found in the [folders described below](#31-files-on-files-on-files).


## 3. Fabrication

> [!IMPORTANT]
> Please read all of [Section 3](#3-fabrication) before proceeding with slicing and printing!

### 3.1. Files on files on files

To allow for the most accessible form of open-source, I have included in this repository all necessary file types which describe the hardware:
* [CAD](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Hardware/v200/CAD): the Autodesk&#x00AE; Fusion `.f3d` files for components and `.f3z` file for the assembly.
* [STL](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Hardware/v200/STL): the `.stl` files of the components, which can be viewed in GitHub <img src="https://github.com/github.png" alt="GitHub" style="vertical-align: middle; height: 1em;">.
* [PROJECT](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Hardware/v200/PROJECT): the example `.3mf` project files of the components, which contain the relevant component orientation and printer settings to generate the G-code.
* [GCODE](https://github.com/cody-c-owen/rigsby-stage-2.0/tree/main/Hardware/v200/GCODE): the example `.gcode` files to illustrate the file size, material type, and print duration in the file names.

> [!WARNING]
> The files in the PROJECT folder are based on a specific slicer and printer and may not be readable in all slicer programs.
> The files in the GCODE folder are based on a specific slicer and printer and will not be readable on all printers.

### 3.2. 3D printing

The components in the following sections can be 3D printed using a conventional FDM printer and slicer software. Slicer software is used to convert an `.stl` file into a `.3mf` file which then can be used to generate the `.gcode`. The `.stl` file describes the geometry of a component. The `.3mf` file describes the project, consisting of the geometry of the component, its orientation on the build plate of the printer, and the printer settings. The `.gcode` file is the list of commands to the printer to manufacture the component.

For a demonstration of the fabrication of the 3D-printed components for the v200, I show here how I oriented and printed the components. I used the slicer software [Prusa Slicer](https://www.prusa3d.com/p/prusaslicer/) for each of the components to import the `.stl` file, create the `.3mf` project file, and finally generate the `.gcode` file. I used an [Original Prusa i3 MK3S](https://help.prusa3d.com/product/mk3s) (print volume: 210 by 210 by 250 mm LxWxH) printer for printing the components. I printed all components in white or black standard PLA filament. Unless otherwise specified, I used default settings of the slicer.

#### 3.2.1. Leg

Import [rigsby stage leg v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20leg%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20leg%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20leg%20v200%20build%20plate%203mf.jpg" height="240" ></p>

Use the following slicer settings:

| **Print settings** | **Values**                  |
| ------------------ | --------------------------- |
| Layer height       | 0.2 mm                      |
| Infill             | 15 %                        |
| Infill pattern     | Gyroid or similar           |
| Brim               | Outer                       |
| Supports           | Everywhere: grid or organic |
| Seam position      | Aligned                     |

Four (4) *leg* components are required to be printed.

#### 3.2.2. Light source

Import [rigsby stage light source v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20light%20source%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20light%20source%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20light%20source%20v200%20build%20plate%203mf.jpg" height="240" ></p>

Use the following slicer settings:

| **Print settings** | **Values**        |
| ------------------ | ----------------- |
| Layer height       | 0.2 mm            |
| Infill             | 15 %              |
| Infill pattern     | Gyroid or similar |
| Brim               | None              |
| Supports           | None              |
| Seam position      | Aligned           |

> [!NOTE]
> Due to the lack of brim, I recommend applying [3D-print adhesive spray](https://www.3dlac.com/tienda/gb/adhesives/19-3dlac-adhesive-spray-400ml-8411322235803.html) to the build plate—prior to warming the build plate—to mitigate the risk of edge warping.

One (1) *light source* component is required to be printed.

#### 3.2.3. Polarizer source

Import [rigsby stage polarizer source v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20polarizer%20source%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20polarizer%20source%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20polarizer%20source%20v200%20build%20plate%203mf.jpg" height="240" ></p>

Use the following slicer settings:

| **Print settings** | **Values**        |
| ------------------ | ----------------- |
| Layer height       | 0.2 mm            |
| Infill             | 15 %              |
| Infill pattern     | Gyroid or similar |
| Brim               | None              |
| Supports           | None              |
| Seam position      | Random            |

> [!NOTE]
> Due to the lack of brim, I recommend applying [3D-print adhesive spray](https://www.3dlac.com/tienda/gb/adhesives/19-3dlac-adhesive-spray-400ml-8411322235803.html) to the build plate—prior to warming the build plate—to mitigate the risk of edge warping.

Two (2) *polarizer source* components are required to be printed.

#### 3.2.4. Ice source

Import [rigsby stage ice source v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20ice%20source%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20ice%20source%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20ice%20source%20v200%20build%20plate%203mf.jpg" height="240" ></p>

Use the following slicer settings:

| **Print settings** | **Values**        |
| ------------------ | ----------------- |
| Layer height       | 0.2 mm            |
| Infill             | 15 %              |
| Infill pattern     | Gyroid or similar |
| Brim               | None              |
| Supports           | None              |
| Seam position      | Aligned           |

> [!NOTE]
> Due to the lack of brim, I recommend applying [3D-print adhesive spray](https://www.3dlac.com/tienda/gb/adhesives/19-3dlac-adhesive-spray-400ml-8411322235803.html) to the build plate—prior to warming the build plate—to mitigate the risk of edge warping.

One (1) *ice source* component is required to be printed.

#### 3.2.5. Gear big

Import [rigsby stage gear big v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20gear%20big%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20big%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20big%20v200%20build%20plate%203mf.jpg" height="240" ></p>

> [!IMPORTANT]
> The *gear big* must be oriented upside down on the build plate to ensure a smooth surface for the lip that is in contact with the *polarizer source*. If you look at the upper and lower inner lips on *gear big*, you will see the upper lip is smaller and the lower lip is bigger: the bigger lip needs to be facing up on the build plate.

Use the following slicer settings:

| **Print settings** | **Values**                  |
| ------------------ | --------------------------- |
| Layer height       | 0.2 mm                      |
| Infill             | 15 %                        |
| Infill pattern     | Gyroid or similar           |
| Brim               | None                        |
| Supports           | Everywhere: grid or organic |
| Seam position      | Random                      |

> [!NOTE]
> Due to the lack of brim, I recommend applying [3D-print adhesive spray](https://www.3dlac.com/tienda/gb/adhesives/19-3dlac-adhesive-spray-400ml-8411322235803.html) to the build plate—prior to warming the build plate—to mitigate the risk of edge warping.

Two (2) *gear big* components are required to be printed.

#### 3.2.6. Gear small

Import [rigsby stage gear small v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20gear%20small%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20small%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20small%20v200%20build%20plate%203mf.jpg" height="240" ></p>

> [!IMPORTANT]
> The *gear small* must be oriented upside down on the build plate to ensure a smooth surface for the lip that is in contact with the *polarizer source*.

Use the following slicer settings:

| **Print settings** | **Values**                  |
| ------------------ | --------------------------- |
| Layer height       | 0.2 mm                      |
| Infill             | 15 %                        |
| Infill pattern     | Gyroid or similar           |
| Brim               | None                        |
| Supports           | None                        |
| Seam position      | Random                      |

Two (2) *gear small* components are required to be printed.

#### 3.2.7. Gear shaft

Import [rigsby stage gear shaft v200.stl](https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Hardware/v200/STL/rigsby%20stage%20gear%20shaft%20v200.stl) into the slicer and set the following orientation on the build plate:

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20shaft%20v200%20build%20plate%20stl.jpg" height="240" > <img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%20gear%20shaft%20v200%20build%20plate%203mf.jpg" height="240" ></p>

Use the following slicer settings:

| **Print settings**               | **Values**        |
| -------------------------------- | ----------------- |
| Layer height                     | 0.2 mm            |
| Vertical shell (wall) perimeters | 4                 |
| Infill                           | 50 %              |
| Infill pattern                   | Gyroid or similar |
| Brim                             | None              |
| Supports                         | None              |
| Seam position                    | Aligned           |

> [!NOTE]
> Due to the lack of brim, I recommend applying [3D-print adhesive spray](https://www.3dlac.com/tienda/gb/adhesives/19-3dlac-adhesive-spray-400ml-8411322235803.html) to the build plate—prior to warming the build plate—to mitigate the risk of edge warping.

One (1) *gear shaft* component is required to be printed.

## 4. Components to purchase

You will need to purchase the following equipment which cannot be 3D printed.

### 4.1. Light panel
The *light panel* can be a tracing lightpad, a light bulb with a diffuser, a modified ceiling light, whatever suits your needs. Make sure to find out the color temperature of the *light panel* (e.g., 4000 k), you will need it for analysis at some point.

In the Netherlands, I bought this [ceiling light](https://www.gamma.nl/assortiment/prolight-plafondlamp-vigo-led-12w-rond-17cm-wit-ip20/p/B348453?channable=00b9c86964004233343834353311&gclsrc=aw.ds&&utm_source=google&utm_medium=cpc&utm_campaign=PPC%20-%20Shopping%20-%20SB%20-%20DECO%20-%20114%20VERLICHTING%20-%20Push&utm_id=23560144745&bg_source=ga&bg_campaign=23560144745&bg_kw=pla-2506046827665-mi-100421043-pi-B348453-ppi-2506046827665&bg_source_id=797231343751&mt=&stmt=&tid=pla-2506046827665&kw=&gad_source=1&gad_campaignid=23560144745&gbraid=0AAAAADqUGn8PtnCNiaXY0YKGj4UbHkqy2&gclid=Cj0KCQiA_bnYBhDcARIsANd3ZIricqIBlnJkLZHat-_uii5HOHPQLbZnPmUOPNr7C3XC8TTkPjU8_RkaAiTmEALw_wcB) and fitted it with this [adapter](https://www.gamma.nl/assortiment/handson-eurosnoer-met-schakelaar-wit-2-meter/p/B122937) for conventional electrical outlets. Note that this is definitely not IP rated.

### 4.2. Acrylic plates

No matter the type of acrylic plates you buy, make sure that they are **cast** and NOT extruded acrylic. The difference in manufacturing is this:
* Cast acrylic is poured into a mold and allowed to settle and cool to gain its form, releasing any residual stresses from the pouring process.
* Extruded acrylic is forced through a mold or form into its shape, which retains the residual stresses during cooling.

Extruded acrylic contains residual stresses which are visible as stress-induced birefringence and will visually interfere with your transmitted light system (e.g., you can observe this in a transparent ruler). Cast acrylic is much less likely to have stress-induced birefringence. If you do not believe me, order one of each and compare them in crossed-polarized light.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/transparent%20ruler%20crossed%20polarized%20light.jpg" width="480" >

#### 4.2.1. Polarizer plates

To support the polarizer sheets, you will need to order cast acrylic plates:
* four (4) items: 170 mm diameter, 3 mm thickness.

In the Netherlands, I was able to order these plates at [kunststofplatenshop.nl](https://kunststofplatenshop.nl/product/plexiglas-helder-3-mm/?configId=ccbb395b-00c3-4249-bf5f-08df4f8d19a0&configToken=960496e04c9d2190159622c2d632ec43).

#### 4.2.2. Ice specimen plates

To support the ice specimens, you should order cast acrylic plates:
* two (2) items: 120 mm by 120 mm by 10 mm thickness.

In the Netherlands, I was able to order these plates at [kunststofplatenshop.nl](https://kunststofplatenshop.nl/product/plexiglas-helder-10-mm/?configId=d7361a25-42a4-499b-bfda-08df4f8d19a0&configToken=a9e6b37cf1c7a59ea89400f7590febcd).

### 4.3. Polarizers
Linear polarizing sheets can be ordered from optics manufacturers. I have had success with [Edmund Optics](https://www.edmundoptics.eu/) and [Thorlabs](https://www.thorlabs.com/) in the past. For example, a linear polarizer which fits the v200 is the [150 x 150mm 38% Transmission Linear
Polarizing Film (XP38)](https://www.edmundoptics.eu/ViewDocument/prnt_20240.pdf) from Edmund Optics.

The polarizers will have to be cut to size: a diameter of 170 mm. 

> [!NOTE]
> Each polarizer sheet comes with a plastic protective film covering both sides. I strongly recommend NOT removing them until after you have cut the polarizer into its final shape and size. Only after you have cut the polarizer do I suggest removing the protective film, and really only immediately before placing the polarizers between the acrylic polarizer plates. I say this because the polarizers can be easily scratched or damaged, and that damage is quite visible when viewing the transmitted light system. The other benefit to keeping the protective film on until installation is that you can mark the film with marker for more accurate cutting of the film.

### 4.4. Wave-plate
A wave-plate sheet can be ordered from optics manufacturers. I have had success with [Edmund Optics](https://www.edmundoptics.eu/) and [Thorlabs](https://www.thorlabs.com/) in the past. For example, a wave-plate which fits the v200 is the [100 x 100mm, λ/4 RETARDER FILM (WP140HE)
](https://www.edmundoptics.eu/ViewDocument/prnt_14724.pdf) from Edmund Optics.

## 5. Assembly

Once you have printed and purchased all of the components, you can proceed with assembly! Let's begin:

1. Attach the *light source*, *polarizer source*, *ice source*, and other *polarizer source* to two *leg* components as shown below. The connection points need to be pressed firmly together and are held in place by friction.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20assembly%20step01.jpg" width="480" >

2. Stand the assembly upright and attach another *leg* component.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20assembly%20step02.jpg" width="480" >

3. Take the *gear big* and place on it a *polarizer plate*, *polarizer*, and another *polarizer plate* as shown. Make sure the *gear big* is upright, meaning the polarizer sandwich is placed on the smaller inner lip. Do this twice.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20assembly%20step03.jpg" width="480" >

4. Place the *gear big* assemblies on each of the *polarizer source* components. Place the light panel on the *light source*.

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20assembly%20step04.jpg" width="480" >

5. Attach the last *leg* component. Place a *gear small* component on each of the *polarizer source* components. Place the *gear shaft* through the *gear small* components. Et voilà! ¡Ya está!

<p align="center"><img src="https://github.com/cody-c-owen/rigsby-stage-2.0/blob/main/Images/rigsby%20stage%202.0%20v200%20assembly%20step05.jpg" width="480" >

> [!NOTE]
> If you plan to apply the wave-plate, you can place it between the uppermost *polarizer plate* and the upper *polarizer*, at a 45 degree angle to the *polarizer*. When you want to deploy the wave-plate in the transmitted light system, simply flip the *polarizer plate - wave-plate - polarizer - polarizer plate* sandwiched assembly and place it on the upper *gear big*. Now your transmitted light system is circularly polarized!

## 6. Cost estimates
The following table summarizes the costs associated with 3D printing and sourcing components based on my experience[^2]. Be forewarned, the 3D printing estimates are based on success on the first try, which almost never happens; include a cost buffer of 100 % for the 3D printing if you are new to 3D printing.

| Component          | Quantity | Material cost | Fabrication cost | Purchase cost | Subtotal   |
| ------------------ | -------: | ------------- | ---------------- | ------------- | ---------- |
| Light source       |        1 | EUR 2.38      | EUR 0.35         | EUR 0.00      | EUR 2.73   |
| Leg                |        4 | EUR 1.88      | EUR 0.35         | EUR 0.00      | EUR 8.90   |
| Polarizer source   |        2 | EUR 1.88      | EUR 0.30         | EUR 0.00      | EUR 4.35   |
| Ice source         |        1 | EUR 2.50      | EUR 0.35         | EUR 0.00      | EUR 2.85   |
| Gear big           |        2 | EUR 1.13      | EUR 0.25         | EUR 0.00      | EUR 2.75   |
| Gear small         |        2 | EUR 0.13      | EUR 0.05         | EUR 0.00      | EUR 0.35   |
| Gear shaft         |        1 | EUR 0.25      | EUR 0.05         | EUR 0.00      | EUR 0.30   |
| Polarizer plate    |        4 | EUR 0.00      | EUR 0.00         | EUR 3.64      | EUR 14.56  |
| Polarizer          |        2 | EUR 0.00      | EUR 0.00         | EUR 64.50     | EUR 129.00 |
| Ice specimen plate |        2 | EUR 0.00      | EUR 0.00         | EUR 3.63      | EUR 7.26   |
| Wave-plate         |        1 | EUR 0.00      | EUR 0.00         | EUR 33.50     | EUR 33.50  |
| Light panel        |        1 | EUR 0.00      | EUR 0.00         | EUR 21.19     | EUR 21.19  |
| ---TOTAL---        |          |               |                  |               | EUR 227.74 |

> [!NOTE]
> Material quantities were rounded up to the nearest 5 g and were based on a 1 kg PLA filament cost of 25.00 EUR. Fabrication costs were determined based on energy cost of 0.50 EUR per kWh, average printer power consumption of 100 W, and print times were rounded up to the nearest hour. Purchase costs include taxes.

[^2]: Costs are estimated in EUR as of December 2026.

## 7. How to use
The simplest way to use the Rigsby stage 2.0 is to freeze an ice sample to the *ice specimen plate*, place the *ice specimen plate* on the *ice source*, turn on the *light panel*, and view the ice sample in the polarized light! Depending on the thickness and type of the ice sample, you can enjoy the vibrant kaleidoscopic colors of interference coloration from ice birefringence!

### 7.1. Exploration
With your ice sample in the Rigsby stage 2.0, you can use either crossed- or parallel- or circular-polarized light. Begin with the polarizers crossed, meaning extinction of light (darkness) from the *light panel* when the polarizers are perpendicular to each other. You can either slide the *gear shaft* up and out of the lower *gear small* and rotate the upper *polarizer* until light extinction, or you can rotate the *polarizer plates* with the *polarizer* between until light extinction. Now you can rotate the polarizers synchronously and observe the changes in the interference coloration. Now do the same with the polarizers parallel to each other, meaning maximum transmittance of light from the *light panel*. Finally, flip the *polarizer plates* with the *polarizer* and *wave-plate* so that the light passes through the *wave-plate* first and again rotate the polarizers. What do you see?

### 7.2. Thin section analysis
For ice thin section analysis, let's assume here that you have already prepared your excellently made ice thin section. I am in the process of making another GitHub repository for ice thin section preparation; please stay tuned for updates.

You probably have noticed that each *polarizer source* has small azimuthal markings: these are 5 degree increments. I recommend taking photographs of your thin section every 5 degrees in crossed-, parallel-, and circular-polarized light with a digital camera on a tripod or camera stand:
* Crossed-polarized light: 0-85 degrees at 5 degree increments (18 photographs)
* Parallel-polarized light: 0-85 degrees at 5 degree increments (18 photographs)
* Circular-polarized light: 0-175 degrees at 5 degree increments (36 photographs)
* Parallel-polarized light: 0 degrees with transparent ruler in image for scale (1 photograph)

I recommend setting the photograph color space to Adobe RGB, the general settings to manual, the ISO to the lowest or second-lowest value (e.g., 200), and adjust the focus manually to avoid changes during rotation. As mentioned earlier, record or determine the color temperature of the light source. With these images, your thin section is well-captured for analysis. Please review [Owen and Hendrikse (2023)](https://www.sciencedirect.com/science/article/pii/S0165232X22002543?via%3Dihub) for next steps. I am in the process of making another GitHub repository for an updated version of the *Colorice* thin section image processing tool (current version in [![MATLAB](https://img.shields.io/badge/MATLAB-%23e16737.svg?style=flat&logo=matlab&logoColor=white)](https://www.mathworks.com/products/matlab.html), new version will be in [![Python](https://img.shields.io/badge/python-%233776AB.svg?logo=python)](https://www.python.org/) ); please stay tuned for updates.



:construction:_Under construction..._:construction:
