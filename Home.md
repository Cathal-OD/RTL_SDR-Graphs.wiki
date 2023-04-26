# Using RTL-SDR to take readings from a radio telescope and graph the results.

26/4/2023 This is a project I have been working on for the last 2 years. I've built a radio telescope in my garden and I am using a NooElec RTL-SDR with a SawBird+ H1 filter for the hydrogen. The idea of the project is to generate graphs based on readings taken from the device over a number of hours.

The equipment is connected to a Raspberry Pi 400 and I use the rtl_power command prompt utility to collect readings from the receiver. After a lot of experimenting, I wrote code that would give an overall readout of the results but also do a timeline graph of the Hydrogen Line readings (1.4204050575Ghz) to look for bulges or prominences in the graph.

I continue to experiment with the receiver to make it more sensitive. Currently, it is picking up a minor bulge in the Hydrogen Line frequency area but I will keep at it to make it more sensitive.

The coding I have written makes us of the Plotly express library of visualisations.




