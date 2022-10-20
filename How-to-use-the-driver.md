This section explains how to use the driver to generate a given sequence of pulses and acquisitions. 

## Import the driver and set acquisition parameters

The RFSoC driver is imported and a RFSOC station is created using: 
```python 
from RFSoC import RFSoC
rfsoc = RFSoC('RFSoC', 'TCPIP::{}::{}::SOCKET'.format('YOUR_IP',5001))
```

where `'YOUR_IP'` is actually your IP. Then some acquisition parameters can be set using the following commands: 

```python
rfsoc.acquisition_mode('INT')
rfsoc.n_points(n_points)

```
- `acquition_mode()` can be set to 'RAW' or 'INT'. In the first case the raw output of the mixer will be given. In the second case the output is integrated and only the I and Q componant of the recorded signal is given. 
- `n_points()` set the number of time the loop out is repeated ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#sequencer)).



## Pulses and acquisition creation

### Pulses generation

The first step is to fill dictionaries that will contain the pulse (DAC) or acquisition (ADC) parameters. Below a typical pulses dictionary is shown:


``` python 
pulse_sin = dict(label='signal',                   
                 module='DAC',                     
                 channel=channel_ro,               
                 mode='sin',                     
                 start=time_start_dac,          
                 length=ro_length,            
                 repetitions=average,            
                 dead_time=dead_time,       
                 param=param_sin_ro,            
                 LUT=True,                    
                 starting_pointer=0,         
                 parent=None)             
```
The parameters for the pulses are : 
- **label**: label of the pulses, every pulse should have a different label.
- **module**: 'DAC' indicate that this dictionary is a pulse.
- **channel**: DAC channel
- **mode**: 'sin', 'trigger', 'sin+sin' and 'DC' can be used. 'sin' is a sum of a sin and DC component, 'trigger' is sending a trigger only the channel associated with the DAC, 'sin+sin' is a sum of two sin and 'DC' is a DC pulses. 
- **start**: starting time of the pulse in µs
- **length**: pulse length in µs
- **repetitions**: number of times the pulse is played within loop in ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#sequencer))
- **dead_time**: dead time between the pulses and the end of loop in. Hence if only one pulses is played it is the dead time between two pulses. 
- **param**: parameters of the mode used
- **starting_pointer**: shift in time (µs) from the starting address of this pulses ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#digital-to-analogue-dac-lookup-table-lut))
- **LUT**: saving or not the pulses in the DAC memory. It can be used for memory use optimization. If False, it will inherit from the pointer of the previously stored pulses in the same channel 
- **parent**: legacy parameters, can be use to define a pulses start with respect to another one. May not work.  

### Acquisition generation 

```python 
record_sin = dict(label='record_signal',                    
                  module='ADC', 
                  channel=channel_ro, 
                  demodulation_channels=channel_demod,  
                  mode='sin',                          
                  start=time_start_adc, 
                  length=ro_length, 
                  dead_time = dead_time,
                  repetitions=average,
                  param=param_demod,                   
                  LUT=True, 
                  parent=None)
```

The parameters for the acquisition are: 

- **label**: label of the acquisition, every acquisition should have a different label.
- **module**: 'ADC' indicate that this dictionary is an acquisition.
- **channel**: ADC channel
- **demodulation_channels**: ADC LUT on which the recorded signal is sent ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#analogue-to-digital-adc-mixing-scheme)). It should be a list since several LUT can be used
- **mode**: only 'sin' can be used. 'sin' is a sum of a sin and DC component.
- **start**: starting time of the acquisition in µs
- **length**: acquisition length in µs
- **repetitions**: number of times the signal is recorded within loop in ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#sequencer))
- **dead_time**: dead time between the acquisition and the end of loop in. Hence if only one acquisition is played it is the dead time between two acquisition. 
- **param**: parameters of the mode used. It should be a list since several LUT can be used. 
- **LUT**: saving or not the acquisition in the ADC memory. It can be used for memory use optimization. If False, it will inherit from the pointers of the previously stored pulses in the same channel 
- **parent**: legacy parameters, can be use to define a acquisition start with respect to another one. May not work.  

### Pulses and acquisition concatenation and storage

After defining the pulses you want to generate and the acquisition you want to record you have to concatenate them in a Panda DataFram ([see](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)). The following example shows how to do so: 

```python 
import pandas as pd
 
pulses = pd.DataFrame()
pulses = pd.concat([pulses, pd.DataFrame.from_records([pulse_sin])], ignore_index=True)
pulses = pd.concat([pulses, pd.DataFrame.from_records([record_sin])], ignore_index=True)
```

Finally the pulses are stored in the RFSoC station using: 

```python 
rfsoc.pulses = pulses
```

and the Sequencer, DAC and ADC LUT are filled calling: 

```python
rfsoc.process_sequencing_IQ_table()
```


## Function parameters 

To define the pulses and acquisition we have to define the parameters of that pulses, labelled ```param```. For each of them but the 'trigger' (which take None as an argument) they are dictonary. Hereafter are some examples displaying the parameters of the different mode: 

```python 

param_sin = {'amp':amp,
             'freq':freq,
             'phase_offset':phase_offset,
             'dc_offset':dc_offset,}

param_DC = {'amp':amp}

param_sin_sin = {'amp1':amp,
                 'amp2':amp,
                 'freq1':freq1,
                 'freq2':freq2,
                 'phase_offset1':phase_offset1,
                 'phase_offset2':phase_offset2,
                 'dc_offset':dc_offset}

param_trigger = None

```
where `'amp'` controls the amplitude in Volt, `'freq'` the frequency in Hertz, `'phase_offset'` the phase in radian and `'dc_offset'` set an offset in Volt. 

**Important**: because of internal firmware design the `'amp'` set the peak-to-peak amplitude for the DAC while it set the peak amplitude for the ADC. Also the DAC can deliver at max a peak-to-peak signal of amplitude 1V.


## Start the sequence and get output data

Once set up the sequence is started by calling:
```python 
result=rfsoc.IQINT_ALL()
```
if the acquisition mode is INT. Then, the output data are stored in `result`. For the INT mode, it is a 2D list containing 1D arrays corresponding to the list of acquisitions asked. Hence using:

```python 
I_all, Q_all = results
```
you create two 1D lists of 1D arrays, each index corresponding to an ADC channel.


To go further we can give a example where `repetitions` is used to average an acquisition and `n_points()` will be used to sweep an external parameters (for example a microwave source frequency). If all the acquisitions are contained in loop in (and hence no acquisition are only in loop out) like for OneTone or TwoTones the following script can be used: 

```python 

channel_demod = [1,4] # demodulation channels used in this example:


I_tab  = np.empty((rfsoc.n_points(), repetitions, 4))
Q_tab =  np.empty((rfsoc.n_points(), repetitions, 4))


for chd in channel_demod : 

    # I_vec containing all the I values sorted by chronological order
    I_vec = I[chd-1].reshape(rfsoc.n_points(), repetitions)
    # same for Q_vec
    Q_vec = Q[chd-1].reshape(rfsoc.n_points(), repetitions)
    
    I_tab[:,:,chd-1] = I_vec
    Q_tab[:,:,chd-1] = Q_vec
    
I_avg = np.average(I_tab, axis=1)
Q_avg = np.average(Q_tab, axis=1)

```

where `I_avg` and `Q_avg` are two 2D arrays containing the averaged I and Q values as a function of the external parameter controlled by `n_points()` along the first axis and the ADC LUT channels along the second axis. 

The data structure for the RAW mode is slightly different. The pulses sequence is started by calling: 

 ```python
result=rfsoc.RAW_ALL()
```

where `result` is a 1D list containing 2D arrays. Each index correspond to the output of a given ADC LUT. The first axis of the 2D arrays is the pulses number, sorted by chronological order. The second axis is, for a given pulses, its sampled points. Hence, you can use the following script to acces the different pulses: 

```python 

ch_demod = [2, 3, 4] #ADC LUT used for this example

for chd in ch_demod: 
    pulses_per_channel = result[chd-1] # all the pulses in a given channel

    for k in range(len(pulses_per_channel[:,0])):

        pulse = pulses_per_channel[k,:] #take all pulses recorded in the channel one by one 







```





## Useful functions and parameters

Here some parameters: 

```python 
rfsoc.debug_mode = True
rfsoc.display_IQ_progress = True
rfsoc.display_sequence = True  
```
where `debug_mode` is printing informations that can be useful while creating a new sequence or when working on the driver, `display_IQ_progress` shows how much of the total sequence has been played and `display_sequence` is a graphical interface showing the first iteration of loop out ([see](https://github.com/QCoherence/RFSoC/wiki/General-features#sequencer)).

Here is an useful function: 

``` python 
rfsoc.time_conversion(10.1)

```
It ensure that any time used during a pulse sequence is compatible with the clock tick of the sequencer. Careful, when using time vector all the element defining this vector should be pass through this function. An exemple is: 

```python

import numpy as np

time_wait_start =rfsoc.time_conversion(2)
time_wait_stop = rfsoc.time_conversion(20)
time_wait_step = rfsoc.time_conversion(10)
time_vec = np.arange(time_wait_start, time_wait_stop + time_wait_step, time_wait_step)

```
 and not:

```python 
rfsoc.time_conversion(time_vec)

```


