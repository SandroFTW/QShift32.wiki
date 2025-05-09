## SSID & Password
Configure your preferred WiFi credentials. Changes will take effect on the next power cycle.

## Quickshifter Settings
### Ignition Retard
This sets the timing angle in degrees of crankshaft rotation that gets subtracted from the ECUs current ignition timing value BTDC.

Example: Full throttle, 8000 RPM, ECU fires at 28° BTDC (common on 600cc 4cyl), QShift32 is set to 45° (low RPM) and 55° (high RPM), Linear interpolation in code calculates 50° @ 8000 RPM, Resulting Ignition angle is 28° BTDC - 50° = -22° BTDC or +22° after TDC (really late).
Anything below 0° or more negative should unload the gearbox enough for clutchless upshifts. Below -5° or -10° also causes exhaust pops most of the time.

Recommended configuration depends a bit on the option "Full Ignition Cut"

- Full Ignition Cut disabled:

Try to stay below 70-80° for every RPM.

On a 4 cylinder 600cc 35° for low RPM and 60° for high RPM works pretty well to provide smooth shifts and a nice pop sound.

On a single cylinder 125cc 45° for low RPM and 55° for high RPM has about the same effect. Setting it below 30-35° won't work because the gearbox won't unload enough to allow clean shifts.

Setting both to 50° would be a good starting point.

- Full Ignition Cut enabled:

Definetely only recommended if your exhaust doesn't have a catalytic converter installed.

On my 4 cylinder 600cc this makes shifts quite a bit less smooth but will definetely cause a lot louder pops and sometimes even flames.

On a single cylinder 125cc you could even set retard angle to 0°. That way it would act like a typical aftermarket quickshifter module without ignition retard for smooth shifts. The ammount of collected fuel could cause damage to your engine though. In my case it caused really extreme fuel explosions in the exhaust which also hurts the engine and valvetrain long-term. -> Don't use Full Ignition Cut.