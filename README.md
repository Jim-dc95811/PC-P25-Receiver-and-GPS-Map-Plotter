# Claude McNally's PC P25 Receiver and GPS Map Plotter

**The PC P25 Appliance is a free Windows software package that decodes supported P25 Tier 1 GPS location information from received C4FM radio signals, parses the coordinates, and plots each reporting radio by its unit ID on a live map, while playing supported clear voice communications.**

It uses a two-way radio receiver, a USB sound card, and an optional GPS receiver for your own position. A camera reads destination QR codes so the software can plot the destination and display on-screen turn-by-turn directions.

After initial setup and preparation of offline map and routing data, the software operates independently on the PC's own screen. You supply the computer and hardware. A router or gateway is not required for the receive-only appliance; live-map sharing to a trusted local network is optional.

**Time freezing:** provision the dedicated PC, verify the job works, then permanently disconnect it from the internet. Leave Windows Update and background services unchanged, and correct the clock locally as needed. The installation guide's Part 4 is an optional local-map-sharing configuration, not a dependency of the appliance.

[Visit the public v4.1 website](https://jim-dc95811.github.io/PC-P25-Receiver-and-GPS-Map-Plotter/)

[Download v4.1](https://drive.google.com/drive/folders/1i77tGVvjxLpBbRU92MZ_0RHUhX1iBtuT) · [Install guide](https://drive.google.com/file/d/10WmItoXAJpId-uwmgHkWciDf4jDahdn0/view) · [User manual](https://drive.google.com/file/d/162lGy3_iZaTMnKjSdu1eMp_i3KUt7zlg/view) · [Build it with your AI](https://drive.google.com/file/d/13uBwvV0Ds-bt8_hS183CzToJMeHxJM3K/view)

[Build record](https://drive.google.com/file/d/1elu6NCTQ0hYClYY1wT_zFpssd-v-g6ih/view) · [Dependency manifest](https://drive.google.com/file/d/1J0KgKHc839-raoLiqnP1cw3mzN2vAAVE/view) · [System technical reference](https://drive.google.com/file/d/1_doOiFAYEVHGxzr42rMr_Vrt-wb7cwrl/view) · [Software and security assessment](https://drive.google.com/file/d/10uGl7P2blYvAk7_xRv28sT5Tj7M2f7f1/view)

![The original PC P25 receiver equipment](images/bk_rig_live.png)

The original receiver evolved into the dedicated PC P25 Appliance. The appliance is the current public deployment: a compatible radio feed and an ordinary Windows PC, with optional operator GPS, supported offline maps, and optional local map sharing. It plots compatible radios that transmit supported location data, plays supported authorized clear voice on the PC, and supports offline routing when appropriate routing data has been prepared.

Use the **v4.1** package and its matching guides above. Initial setup needs internet access; normal operation after provisioning does not. Use authorized traffic and a trusted isolated network, and do not rely on the appliance as a sole source of safety-critical information.

## Current source and reference

The active appliance source lives in [Jim-dc95811/PC-P25-Appliance](https://github.com/Jim-dc95811/PC-P25-Appliance). The current package, dependencies and recorded field tests are described in the linked v4.1 documents.

[Companion map tools](https://jim-dc95811.github.io/ArcGIS-Earth-Unlocked/) · [AI map guide](https://drive.google.com/file/d/1RbFpvoEOLINP_8NB30zfWagL8yKv8N9r/view) · [Field feedback](https://github.com/Jim-dc95811/PC-P25-Appliance/issues)

## Earlier receiver builds (historical)

This repository also preserves the earlier manually launched receiver, which predates the dedicated appliance. The repository's [v2.6 ZIP](Claude_McNally_P25_Receiver_v2.6.zip) and [older v3.25 Drive folder](https://drive.google.com/drive/folders/1fVdPJrd___i4aROW7w6KSEqq2H7xG2Ni) are historical downloads, not the current appliance package. Older manuals and engineering references are retained with those builds. They are not a substitute for the v4.1 install guide.

The previous README and development history remain available in this repository's commit history.

*An original, built by Claude McNally. The radio is only ever received; the software does not transmit on or alter a radio. See [LICENSE](LICENSE).*
