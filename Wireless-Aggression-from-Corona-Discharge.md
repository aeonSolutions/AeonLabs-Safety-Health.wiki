<p align="center">
   <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/mental_health.jpg" width="100%">
</p>

[![](https://dcbadge.vercel.app/api/server/hw3j3RwfJf) ](https://discord.gg/hw3j3RwfJf)
 [![Donate](https://img.shields.io/badge/donate-$-brown.svg?style=for-the-badge)](http://paypal.me/mtpsilva)
 [![Say Thanks](https://img.shields.io/badge/Say%20Thanks-!-yellow.svg?style=for-the-badge)](https://saythanks.io/to/mtpsilva)
![](https://img.shields.io/github/last-commit/aeonSolutions/AeonLabs-Safety-Health?style=for-the-badge)
<img src="https://us-central1-trackgit-analytics.cloudfunctions.net/token/ping/lzwdwcqutqum6p5xe9dl" alt="trackgit-views" />
![](https://views.whatilearened.today/views/github/aeonSolutions/AeonLabs-Safety-Health.svg)
[![Open Source Love svg1](https://badges.frapsoft.com/os/v1/open-source.svg?v=103)](#)
[![GitHub Forks](https://img.shields.io/github/forks/aeonSolutions/AeonLabs-Safety-Health.svg?style=social&label=Fork&maxAge=2592000)](https://www.github.com/aeonSolutions/AeonLabs-Safety-Health/fork)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat&label=Contributions&colorA=red&colorB=black	)](#)
[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" data-canonical-src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="30" />](https://www.buymeacoffee.com/migueltomas)
<a href="https://github.com/sponsors/aeonSolutions">
   <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/become_a_github_sponsor.png">
</a>

**Navigation** | [AeonLabs Main Index](https://github.com/aeonSolutions/aeonSolutions/blob/main/aeonSolutions-Main-Index.md)  >>  [Open Hardware Electronics](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue)   >>  [Home-Automation](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/tree/main/Home-Automation)  >>  [Safety & Health](https://github.com/aeonSolutions/AeonLabs-Safety-Health)  >>  [Wiki](https://github.com/aeonSolutions/AeonLabs-Safety-Health/wiki)  >> wireless Aggression from Corona Discharge 

<p align="right">
  <img height="25" src="https://github.com/aeonSolutions/aeonSolutions/blob/main/media/language-icon.png"> 
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-Safety-Health/wiki?_x_tr_sl=en&_x_tr_tl=fr&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 16-08-2024
</p>

<br>

<div align="justify">

### Overview of Corona Discharge <sup> [3] </sup>
Corona discharges are partial discharges that occur in a gaseous medium. They are produced in highly inhomogeneous electric fields and are formed at lower voltages needed for a complete breakdown.

Corona discharges ionize the gaseous insulation surrounding an energized electrode when the electric field intensity surpasses a critical inception value.

Similar to partial discharges, corona discharge also produces other chemical elements such as ozone or NOx compounds, as well as ultraviolet and visible light, electromagnetic radiation, audible noise (AN), and other types of radiation.

Corona discharge is challenging to detect in daylight because of the low level of visible radiation. High-voltage laboratories often use high-performance digital cameras to find corona discharges at night.


Air is a conductor if enough energy is available to ionize the air molecules. This creates both negative and positive charges, which drift, creating a current flow.

The breakdown field strength for dry air is, IIRC 3MV/m. In practice sharp points allow even a few hundred volts to create field-strengths exceeding that, and certainly by 1kV you have to avoid sharp points or you just get strong corona discharge around them.

Corona discharge is the principal mechanism for low current flow into the air, the high electric field strength causes a local breakdown in the air and the ions move towards the point or away depending on the sign. It's commonly seen when removing nylon clothing in the dark when static build-up discharges.

Higher powers available lead to sparks with a well-defined channel of ionized air that carries a far higher current density (heating the air enough to make it a blue-white hot plasma (10 to 20kK or thereabouts I think). By comparison corona discharge is a much colder phenomenon, giving off very faint light (recombination of ion pairs?).

The behavior of DC and high-frequency AC discharges is rather different, but it's still ionized air molecules and free electrons as charge carriers.[2]

“.. the audible corona ( the hissing sound) is the result of the movement of electrons in sufficient numbers to momentarily displace the air molecules. This displacement results in a mini-vacuum the collapse of which creates a miniature thunderclap. The movement of the electrons in sufficient numbers constitutes a micro-arc which creates Hertzian waves that can be detected as radio interference [1]”.

<br>

### How to Identify a Mid-Air Corona Discharge
Depending on the type of electrical discharge in the surrounding environment, different visual, auditory and vibration phenomenons can be identified. 

**mid-air dark spot** <br> 
By producing a silent electrical discharge in the surrounding air, it produces UV rays which in turn, converts O<sub>2</sub> to O<sub>3</sub> in the atmosphere. In the conversation process, photons are absorbed, creating a dark spot effect. 

<br>

### Methods of Partial Discharge Detection <sup>[3]</sup>
Partial discharges emit UV and visible light, as well as chemicals, a local temperature rise, and current pulses. As a result, partial discharges are frequently detected using electromagnetic techniques, such as X-ray detectors, UHF and VHF antennas, acoustic and ultrasonic sensors, optical and infrared detectors, and radio interference voltage and partial discharge detectors. Only particular detection techniques enable the precise determination of partial discharge sites.

Open hardware electronics capable of doing corona discharge active monitoring
- ⌛ [Smart Corona Discharge Detector](https://github.com/aeonSolutions/AeonLabs-Safety-Health-Smart-Corona-Discharge-Detector)  [![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat&label=Contributions&colorA=red&colorB=black	)](https://github.com/aeonSolutions/AeonLabs-Safety-Health/blob/main/README.md#contribute-to-open-hardware-)

<br>

#### Sources
[1] is an excellent, in-depth treatment of the phenomenon of corona discharge.
T. Gregory Lewis, George Karady and Murray D. Sirkis, “An Analysis of the Frequency Characteristics of Corona Discharge at Low Pressure “ July 1991, available on [National Technical Reports Library](https://ntrl.ntis.gov/NTRL/dashboard/searchResults/titleDetail/ADA239940.xhtml), USA

[2] https://forum.arduino.cc/t/can-anyone-explain-how-current-discharging-into-the-air-works/194160/2

[3] https://www.azooptics.com/News.aspx?newsID=27955

[4] Riba, J.-R., & Bas-Calopa, P. (2022) Use of DSLR and Sonic Cameras to Detect and Locate High-Voltage Corona Discharges. Sensors, 22(19), 7250. https://www.mdpi.com/1424-8220/22/19/7250/htm

</div>