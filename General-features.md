This section reviews the differents features of the RFSoc firware. 
The goal is not to make a complete review of the architecture of this firmware nor to detail all the SCPI commands but rather to have a brief introduction allowing to understand the possibilities of the RFSoC. For a complete review see [here](http://cowork.neel.cnrs.fr/project-docs/RFSoC_Instrument/). 

### Digital to Analogue (DAC) Lookup table (LUT)

The RFSoc generates signal from 4 DAC for now. In theory there is 8 physical channel but only 4 of them can generate signal for now. 
To generate signal we store the waveforms to be played in the DAC LUT. Each channel can store 128000 points that are played at 2GS/s. Hence, waveforms up to 64µs can be played. 



### Analogue to Digital (ADC) mixing scheme
### Analogue to Digital Lookup table
### Sequencer