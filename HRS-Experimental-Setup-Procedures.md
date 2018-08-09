## High Rate Sedimentation Experimental Setup Procedures
Updated July 2018

#### Original Configuration

<p align=center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/Org%20Config.png" width=500>
</p>

1. Drain the sedimentation tank.
   * Close the valves that would allow backflow into the sedimentation tank’s effluent tube. Disconnect that tube.
   * Close the valve between the flocculator and sed tank.
   * Open the valve that drains the sed tank from the bottom.
   * Disconnect the tube attached to the floc weir and catch the draining fluid in a waste bucket or tub.
   * Reconnect the tube to the floc weir. Turn on the waste pump to drain the floc weir throughout the rest of the setup.
     * The waste pump should be controlled by ProCoDA, so turning it on may require turning on ProCoDA and then manually disabling other pumps.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/DrainSedTank.png" width = 500>
</p>

2. Clean the flocculator and sedimentation tank.
   * Close values leading to the flocculator.
   * Take the disconnected effluent tube (see step 1) and connect it to end of the flocculator.
   * Connect one end of a long cleaning tube to the system just before the **coagulant entry point**.
   * Connect the other end of the cleaning tube to the sink and turn on the faucet slowly. Make sure that the water is not rising more than a couple inches from the bottom of the sed tank. Continue for 30 seconds.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/CleanFloc.png" width = 500>
</p>

3. Clean out the flocculator in the reverse direction.
   * Just before the coagulant entry point, swap the cleaning tube for another tube long enough to reach a waste bucket or tub. This can be a new tube or, as shown in the diagram, the waste tube that drains the sedimentation tank.
   * Connect the cleaning tube to the end of the flocculator.
   * Turn on the sink faucet and gradually accelerate the water speed. This can reach a higher speed than in Step 2, though not high enough for the faucet to  start spraying water.
   * Turn off the faucet and redo all connections that were modified in Steps 1-3.

<p align = center>
  <img src = "https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/ReverseFloc.png" width = 500>
  </p>

4. Clean out the pressure attenuator if there seems to be clay inside.
   * Close valves on either side of the pressure attenuator.
   * If there is water inside the pressure attenuator bottle, turn it upside down (so water does not spill out) and remove the tubes connected to the inlets and outlets.
   * Pour out the contents and rinse the bottle.
   * Add enough water to cover the inlet and outlet holes, screw the cap on, turn the bottle upside down again, and insert the tubes back into the inlets and outlets.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/PressureAtt.png" width = 500>
</p>

5. Disconnect the coagulant tube from system, turn on the pump, and check that coagulant is running through. If it is, reconnect the tube to the system.
   * Make sure the coagulant valve is open. There should be steady drops of solution.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/CoagStock.png" width = 500>
</p>

6. Run water through the system while bypassing the pressure attenuator.
   * While waiting for one of the longer steps of the setup to complete (such as this step), start making the coagulant and clay stocks.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/CleanSystem.png" width = 500>
</p>

7. After the water reaches the top of the sed tank, shut off the water pump and drain the sedimentation tank again.
   * Repeat steps 5 and 6 about two to three more times to achieve a more thorough cleaning of the sed tank.
<br></br>

8. Run water only through the system _with_ the pressure attenuator included until effluent turbidity stabilizes near 0 NTU (ideally below 1.0 NTU). It is natural for influent and effluent turbidity to rise at first in this step.
   *  Troubleshooting Pressure Buildup
      * If the water level is rising steadily in the pressure attenuator (and it was already above the outlet), there is still pressure buildup in the system, most likely due to a closed valve or air in the tubing.
      * If there may be air, redirect flow to waste instead of the flocculator (after the influent turbidimeter) until the pressure stabilizes.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/Effluent0NTU.png" width = 500>
</p>

9. Clean out the influent and effluent turbidimeters. Refer to the [AguaClara Tutorial Wiki Page](https://github.com/AguaClara/aguaclara_tutorial/wiki/Cleaning-a-Turbidimeter) for more details on how to do this.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/Cleanturbidimeters.png" width = 500>
</p>

10. Direct the flow to waste instead of the flocculator as shown in the diagram below.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/Stabilizeinfluent.png" width = 500>
</p>

11. Turn on the clay stirrer, make sure that the ProCoDA state is ON, and then start the clay pump.
    * Note: While on internal control mode (INT), the clay pump must be controlled manually. While on external control mode (EXT), it must be controlled programmatically.
    * If ProCoDA should be, but is not controlling the clay pump, press the INT/EXT button on the pump to toggle its control mode to internal, start the pump, and then toggle back to external control mode.

12. Allow stabilize influent turbidity to 100 NTU. With the appropriate clay stock concentration and PID constants, this will take several minutes.

13. Redirect the flow back to the flocculator and main system. Turn on the coagulant pump to start the experiment.

<p align = center>
  <img src="https://raw.githubusercontent.com/AguaClara/high_rate_sedimentation/master/Images/Setup/Runexperiment.png" width = 500>
</p>