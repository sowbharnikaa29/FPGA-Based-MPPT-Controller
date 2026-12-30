# Solar-MPPT using FOCV Algorithm
	FPGA-Based Fractional Open-Circuit Voltage MPPT Controller
A MULTIPLIER-FREE FRACTIONAL OPEN-CIRCUIT VOLTAGE MPPT CONTROLLER FOR LOW-POWER SOLAR ENERGY HARVESTING SOCS 
In general, battery-less solar energy harvesting systems (EHS) for Internet-of-Things (IoT) end nodes include a Perturb and Observe (P&O) controller in the PV panel to operate in Maximum Power Point (MPP) tracking. An important digital cost in the power budget, to be monitored by the P&O controller's mixed-mode EHS system-on-chip, is the power consumed by the power and power registers multiplier, which is a two way voltage times current multiplier to provide power and power registers. A new Maximum Power Point Tracking (MPPT) controller is proposed in this paper, which does not need to use any multiplier, but uses Fractional Open Circuit Voltage (FOCV) technique. Every so often, the controller spins the panel samples and calculates a reference voltage as a fixed fraction of the open circuit voltage using shift and add and adjusts the working point with a dead band voltage comparator. The baseline P&O and the proposed FOCV controller have been implemented both in Verilog and both have been ally-verified and synthesized using Cadence timing constraints and Cadence simulation library that is based on the TSMC 180 nm standard cell library. The proposed design saves 65.6 % on the leaf cell count, 65.3 % on cell area, 77.0 % on reported power, 5.3 % on critical path delay and 40.5 % on sequential instances with an increase in setup slack from 3224 to 3542 ps. Overall, the work demonstrates a smaller digital MPPT datapath to be used in battery-less low-power solar EHS SoCs, and defines the tracking accuracy/panels isolation trade-offs of FOCV.

Existing System
The conventional Perturb and Observe (P&O) algorithm is used as the existing MPPT approach.

Proposed System
The proposed system implements the Fractional Open-Circuit Voltage (FOCV) technique.

The maximum power point voltage is estimated using:

VMPP = k × VOC

Where:

VMPP = Maximum Power Point Voltage

VOC = Open-Circuit Voltage

k = Fractional voltage constant

Objective
To investigate an FPGA-based FOCV MPPT implementation and evaluate its design characteristics through simulation and synthesis results.

