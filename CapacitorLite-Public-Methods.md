# CapacitorLite(int outPin, int inPin)
Constructor

## Parameters
outPin : digital (or analog pin) for one side of capacitor

inPin  : analog pin for other side of capacitor

## Returns
None

## Notes
CapactitorLite uses much less program memory than the standard **Capacitor** object and the measurement
time is always fast (slightly more than the time it takes to perform a ADC reading).

# unsigned int Measure()
Measure capacitance between **inPin** and **outPin**

## Parameters
None

## Returns
Capacitance in pF * 100, e.g. 47.2pF is returned as 4720

## Notes
Measurement time is the same for all capacitors. Return value for capacitors bigger than 655pF is 65535.

# void ShowDebug(bool on)
Print diagnostic information to the Serial port.

## Parameters
on = true to show diagnostic data, on = false to stop printing data

## Returns
None

## Notes
First call to this method (with on **true**) prints the stray capacitance. This can be adjusted by calling the **Calibrate()**
method. Also ADC measurements are printed (by **Measure()** method) until **ShowDebug(false)** is called.

# void Calibrate(float strayCap)
Set stray capacitance

## Parameters
strayCap:  stray capacitance

## Returns
None

## Notes
The stray capacitance is set to a default value depending on the board being used. In practice this value may
differ to the actual value of the board you are using. You can get the default value by calling
**ShowDebug(true)**. Adjusting this value will alter the value returned by the **Measure()** method.

# void SetResolution(int bits)
Only available on SAM boards (e.g. Arduino Due). Sets the resolution of the ADC readings.

## Parameters
bits: number of bits, from 1 to 32

## Returns
None

## Notes
This may improve the accuracy of the measurement. The resolution defaults to 10. Likely values to use are 12 or 14 bits, but
some boards may support 16 bits (this is not tested).
