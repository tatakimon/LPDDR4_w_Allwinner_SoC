# LPDDR4 with Allwinner H616 SoC SBC Design

This repository contains the design files for a custom, high-speed Single Board Computer (SBC) featuring the Allwinner H616 Application Processor (Quad-core Cortex-A53) and LPDDR4 SDRAM.

## Project Description
* **Processor:** Allwinner H616 SoC
* **Memory:** LPDDR4 SDRAM (BGA-200 package configuration)
* **Power Management:** X-Powers AXP313A PMIC
* **Design Tool:** KiCad 9.0 (Nightly/Stable)

## Design Update / Status Notice
> [!IMPORTANT]
> The initial version of this design was built using a highly restrictive 4-layer stackup. Because the simulation results (Time Domain Reflectometry/Impedance profiles and S-parameters) showed poor signal integrity and high impedance mismatches on the DDR4 high-speed routing bus, we are actively upgrading the board design.
> 
> We are transitioning the layout to a robust **6-layer controlled-impedance stackup** (targeting JLCPCB JLC06161X-3313 parameters) to optimize return paths, relax track tolerances, and achieve stable $50\,\Omega$ single-ended and $100\,\Omega$ differential memory routing.
