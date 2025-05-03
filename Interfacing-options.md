The output terminals of this module can tolerate a maximum of 45V with a continuous current of 150mA per pin. Each output pin has a voltage clamp for protection against inductive transients. Therefore, this module can be used to operate relays, solenoids, or medium current contactors.

## Interface series of low current LEDs

![LED interface](sample-driver-interface-sample1-r2.png)

If the voltage of the supply is 12V and two 2.2V LEDs are used, a 470Ω resistor is recommended.

An arrangement similar to the one illustrated above can be used to drive low-power LEDs, seven-segment displays, LED bar graph modules, etc.

## Interface inductive loads

![Inductive load interface](sample-driver-interface-sample2.svg)

It is recommended to use individual heatsinks for the driver ICs when driving high-current inductive loads with this output module. While the printed circuit board has heat transfer traces, the addition of individual heatsinks can increase the durability of the module.

The heat distribution of the PCB and driver ICs are shown in the image below.

![Heatmap of the module with inductive load](heatmap.jpg)

The test setup used to obtain these results involved attaching eight 24V automotive-grade relays into terminals J302 and J305 for 8 continuous hours.