~~~~~~~~~~~~~~~~~~~~~~~~
topic ns/arduino_send
~~~~~~~~~~~~~~~~~~~~~~~~
1) value_share
```
{
"cmd":"value_share",
"device_name": "sth",
"val": 12341.23
}
```

2) node_introduction
```
{
"cmd":"node_introduction",
"device_name": "sth",
"sensor_type": "sth",
"is_active": "true",
"old_name": "-",
"send_interval": "0.5",
"is_test_mode_active": "false"
}
```
~~~~~~~~~~~~~~~~~~~~~~~~
topic ns/arduino_change
~~~~~~~~~~~~~~~~~~~~~~~~
1) change_active_self
```
{
"cmd": "change_active_self",
"device_name": "sth",
"activeself": "sth"
}
```

2) change_name
```
{
"cmd": "change_name",
"device_name": "device",
"new_name": "new_name"
}
```

3) introduction_request
```
{
"cmd": "introduction_request"
}
```

4) test_mode
```
{
"cmd":"test_mode",
"device_name": sth,
"is_active": "true"
}
```

5) change_send_interval
```
{
"cmd":"change_send_interval",
"device_name": sth,
"interval": "0.5"  
}
```
~~~~~~~~~~~~~~~~~~~~~~~~
topic ns/raspberry_change
~~~~~~~~~~~~~~~~~~~~~~~~
1) change_sensor_minmax
```
{
"cmd": "change_sensor_minmax",
"min": "12",
"max": "54"
}
```

2) change_scale
```
{
"cmd": "change_scale",
"scale_name": "c#",
"scale_type": "minor"
}
```

3) change_octave_range
```
{
"cmd":"change_octave_range",
"start_octave":"2",
"octave_nums":"3"
}
```

4) change_chord_mode_active 
```
{
"cmd":"change_chord_mode_active",
"isactive":"true"
}
```

5) change_sound_out_active
```
{
"cmd":"change_sound_out_active",
"isactive":"true"
}
```

6) change_midi_out_active
```
{
"cmd":"change_midi_out_active",
"isactive":"true"
}
```

7) change_sound_wavetype
```
{
"cmd":"change_sound_wavetype",
"wave_type":"sine"
}
```

8) change_sound_duration
```
{
"cmd":"change_sound_duration",
"duration":"0.5"
}
```

9) introduction_request
```
{
"cmd": "introduction_request"
}
```
