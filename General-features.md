This section reviews the differents features of the RFSoc firware. 
The goal is not to make a complete review of the architecture of this firmware nor to detail all the SCPI commands but rather to have a brief introduction allowing to understand the possibilities of the RFSoC. For a complete review see [here](http://cowork.neel.cnrs.fr/project-docs/RFSoC_Instrument/). 

### Digital to Analogue (DAC) Lookup table (LUT)

The RFSoc generates signals from 4 DAC for now. In theory there is 8 physical channels but only 4 of them can generate signal for now. 
To generate signal we store the waveforms to be played in the DAC LUT. Each channel can store 128000 points that are played at 2GS/s. Hence, waveforms up to 64µs can be played. 

The waveforms are stored at a given address of the LUT memory. For example, in the figure below, representing the LUT memory of DAC 1, two waveforms of respectively three and two points are stored at the address 0 and 5. 

![mem_git_1](https://user-images.githubusercontent.com/116007376/196684051-d0b86840-ae4d-4496-a230-60df083d3304.svg)

In addition to that, pointers can be set to define from where in the memory the DAC will start to play. Also, memory case can be set to a value that will stop the DAC. Hence, using these two features we store the pulses in the way depicted in the following figure: 

![mem_git_2](https://user-images.githubusercontent.com/116007376/196687792-635f89c3-d6bf-4c37-9e70-ed9f9c4cbeb4.svg)

Each waveforms is attached to a pointer used to keep track of the starting address. Also, each waveforms is separated by a stop bit (crossed out box). The pointer can be shifted from the start of the stored waveform simply by pointing towards a different address. For example it could be address 1 of the depicted LUT for the first pulses.

Note that DAC pointers can be set every multiple of 11 waveform points.  

### Analogue to Digital (ADC) mixing scheme

The RFSoc can acquire signals from 4 different ADC. As for the DAC, the cards is equiped with 8 physical channels but only 4 of them can be used for now. An acquired signals can be mixing to the LUT of the ADC. Before describing the ADC LUT structure we will do an overview of the routing between the ADC input and the mixers. In the following figure we see the different routing that are possible for the ADC. 

![adc_wiring_git](https://user-images.githubusercontent.com/116007376/196693967-a16033dd-db20-4092-b2f1-0e17bf95c1a8.svg)

For example, ADC 1 can be sent to the ADC LUT mixer 1, 2, 3 or/and 4 simultaneously while ADC 4 can be sent to the ADC LUT mixer 3 or/and 4. This allows multiple demodulation on the same input signal. 

### Analogue to Digital Lookup table

As with the DAC LUT, each ADC LUT can store up to 128000 points per channel that can be read at 2GS/s. However,the structure is quite different. First, you have to define the number of points to acquire per channel in the sequencer. Moreover, as shown in the following figure: 

![mem_ch_git_2](https://user-images.githubusercontent.com/116007376/196699075-9e9dc71b-713f-47dc-b8ca-1d2598279c61.svg)

we can define three pointers for the ADC: 
- a start pointer, it has the same role as for the DAC. 
- a loop pointer, it will be the new start address after the first stop.
- a stop pointer, it is where the LUT stop playing and restart from the loop pointer if needed. 

Therefore, the LUT will play from the start pointer to the stop pointer and loop from the loop pointer to the stop pointer until it has the set number of points. For now, the driver only allow the loop pointer to be the same as the start pointer. Moreover the start pointer is fixed at the beginning of the stored pulse.   

Note that ADC pointers can be set every multiple of 8 waveform points.

### Sequencer

The sequencer plays a set of instruction as a function of time. It plays a new instructions any every clock tick, that are happening every 4ns with the current cards. Note that in practice some instructions take more than one clock tick (see [here](http://cowork.neel.cnrs.fr/project-docs/RFSoC_Instrument/sequencer/)). 

Some typical instructions are: 
- Start or stop ADCx / DACx
- Set start address ADCx / DACx
- Set loop and stop address of ADCx
- Set number of points to acquire ADCx
- Set routing between ADCx and ADC LUTx
- Set the start and stop point of a loop
- ...

As shown in the following figure : 

![seq_git](https://user-images.githubusercontent.com/116007376/196715961-7d2b3ca8-ca28-43ff-82dd-0ace740428d9.svg)

a set of instructions can be looped in the sequencer. Here the instruction 1 to 6 are looped a given number of time. As of now the firmware allows to concatenate and/or define up to 15 loops.
However for now only two loops are allowed in the driver. Moreover, they should respect the following structure: 
  
![seq_git_2](https://user-images.githubusercontent.com/116007376/196718014-93287083-6cad-47ea-a909-352a43dc2c7b.svg)

- a loop in that can start at any instruction but as to be the last set of instructions. 
- a loop out that encapsulate the all sequence.



