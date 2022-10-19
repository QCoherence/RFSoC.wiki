This section explains how to use the driver to generate a given sequence of pulses and acquisitions. 

### Pulses generation

The first step is to fill dictionaries that will contain the pulse (DAC) or acquisition (ADC) parameters. Below a typical pulses dictionary is shown:


``` python 
pulse_sin = dict(label='signal',                   # label of the pulse 
                 module='DAC',                     # 'DAC' or 'ADC'
                 channel=channel_ro,               # DAC channel
                 mode='sin',                       # if DAC 'sin', 'trigger', 'sin+sin' can be used
                 start=time_start_dac,             # starting time 
                 length=ro_length,                 # pulse length
                 repetitions=average,              # number of times the pulse is played within two loop
                 dead_time=dead_time,              # deadtime between two identical pulses when using 'repetitions' >1
                 param=param_sin_ro,               # sin parameters
                 LUT=True,                         # saving or not the pulses in the DAC memory
                 starting_pointer=0,               # where to set the starting pointer from the starting time
                 parent=None)                      # legacy/ not used in this version 
```
the parameters for the pulses are : 
- label: label of the pulses, every pulse should have a different label.
- module: 'DAC' indicate that this dictionary is a pulse.
- channel: DAC channel
- mode: 'sin', 'trigger', 'sin+sin' and 'DC' can be used. 'sin' is a sum of a sin and DC component, 'trigger' is sending a trigger only the channel associated with the DAC, 'sin+sin' is a sum of two sin and 'DC' is a DC pulses. 
- start: starting time of the pulse in µs
- length: pulse length in µs
- repetitions: number of times the pulse is played within [loop in](https://github.com/QCoherence/RFSoC/wiki/General-features#sequencer) 
- dead_time: dead time between the pulses and the end of loop in. Hence if only one pulses is played it is the dead time between two pulses. 
- param: parameters of the mode used
- LUT: saving or not the pulses in the DAC memory. It can be used for memory use optimization. 
- starting_pointer: shift in time (µs) from the starting address of this pulses ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#digital-to-analogue-dac-lookup-table-lut))
- parent: legacy parameters, can be use to define a pulses start with respect to another one. May not work.  


### Function parameters 
### Acquisition parameters
### Output data format
### Useful functions