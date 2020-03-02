[[img2/34-fx-bins.jpg]]
## Bin 00 - 09
The result will be the Sum off all results of the selected FFT BINS.

## Bin 10 - 19
If (SUM > Trigger) return (SUM) else (0)


## Bin 20 - 29
IF (SUM > Trigger) RETURN (255-SUM) else (255)

## Bin 30 - 39
IF (SUM > Trigger)  RETURN (SV + SUM) else (Start Val)


## Bin 40 - 49
IF (SUM > Trigger) RETURN (Start Val - SUM ) else (Start Val)