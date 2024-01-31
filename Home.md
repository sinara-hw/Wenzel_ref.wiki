It's main oscillator DIOT card delivering clean reference for lasers, trapping field generator and Kasli.

Initial specification:
* Footprint for Wenzel 100MHz but also OLA500x oscillators with even better specs
* SPI DAC for tuning (part of PLL system) + external optional analogue tuning input (pigtail needed)
* Clocker-like fanout but with the possibility of changing the division ratio on some outputs (to get i.e. 10MHz)
* Three 100MHz Outputs after passive splitter
* Four 10MHz (programmable) Outputs capable of driving Toptica lasers (+6dBm) + one extra available via pigtail
* One 10MHz (programmable) signal routed to the controller via LVDS
* EEM & DIOT form factor
* We plan to add optional timing receiver card mezzanine in the next revision. It would accept WR timing and 10MHz + PPS or even have a GPS receiver.


![](https://private-user-images.githubusercontent.com/4325054/296791601-8591adc1-9ce9-4ae4-8b0b-91ff1afe8fb0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDY3MDYwNTcsIm5iZiI6MTcwNjcwNTc1NywicGF0aCI6Ii80MzI1MDU0LzI5Njc5MTYwMS04NTkxYWRjMS05Y2U5LTRhZTQtOGIwYi05MWZmMWFmZThmYjAucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDEzMSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAxMzFUMTI1NTU3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9YzIwMWY5MjU2N2EzNDNjNmIwNjkxNGQ5MzA1YWI3MWE3NDVhODE1Y2ZiMTRlNzIzNzAxMDcwMjliNjZiNWM1OSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.Nl4IHiWAsrPqSHF47rKw3iKGMDKzIsUnq9Jlc3SLNj4)