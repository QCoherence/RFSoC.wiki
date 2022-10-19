This section explains how to use the driver to generate a given sequence of pulses and acquisitions. 

### Pulses generation

``` python 
pulse_sin = dict(label='signal',                            # label of the pulse 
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

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```


### Function parameters 
### Acquisition parameters
### Output data format
### Useful functions