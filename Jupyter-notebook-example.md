Some Jupyter notebooks are available [here](https://github.com/QCoherence/RFSoC/tree/main/Noteboook_example).

### Ramsey 

This notebook is generating a Ramsey type sequence: 

![ramsey](https://user-images.githubusercontent.com/116007376/196961870-45386284-b819-4cc0-8bae-150ca788dd18.png)

Two excitations pulses are sent in DAC 2 with a varying time between the two pulses. A readout pulses is send in DAC 1 and recorded in ADC 1. We also send a trigger in DAC 3. 

To construct this sequence we only use loop out. Hence this notebook is a good way to understand how to construct a quite complex sequence with only one loop. Moreover, since all excitation and readout pulses together with the acquisitions parameters are identical with only store once all of these pulses in the LUT for memory optimization. Thus, it can be used to understand the `LUT` function.  

### One-tone

This notebook is generating a one-tone sequence. It is the simplest sequence using both loop in the sequencer: 

![Onetone](https://user-images.githubusercontent.com/116007376/196962158-fcb9b3d3-e219-41e5-9e58-0ea25f9e3de2.png)

the darkest colour indicates the sequence stored in loop in. This notebook is a good way to understand how to implement a two loop sequence and hence how to play with the `dead-time` parameter. 

Also the notebook shows how to treat the data for such concatenated loops.

### On-Off pulses 
This sequence is a good example using the loop in and out while using two pulses in the loop in. It first sends a trigger to another apparatus (for example a microwave sources) and play two pulses, one of the wanted amplitude and a second one of amplitude 0: 

![onoff](https://user-images.githubusercontent.com/116007376/196962176-9c0c5454-116b-4e48-8182-9c90201449e9.png)

It can be used to subtract a setup background. Because there is more than one pulses in loop in the dead time management is a bit more tricky.

This notebook can also be used to understand how to play with the data format when you have interleaved pulses. 


### Rabi 

![Onetone](https://user-images.githubusercontent.com/116007376/197238105-5910755a-6ae2-4c9d-9ae6-62c3a2b41358.png)

