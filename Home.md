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


![](https://private-user-images.githubusercontent.com/4325054/309735787-8c2f7ccc-a849-4d65-a638-b5f965f8af29.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDk1NTE2OTMsIm5iZiI6MTcwOTU1MTM5MywicGF0aCI6Ii80MzI1MDU0LzMwOTczNTc4Ny04YzJmN2NjYy1hODQ5LTRkNjUtYTYzOC1iNWY5NjVmOGFmMjkuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDMwNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAzMDRUMTEyMzEzWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWNhNDI4NjI3ODVhNzY1OWNiNDY1MjcxYTM0MWZiZGI2N2Q2MWEyYzk5YTc1NzMxMDkwOGExOGJmN2RmNjNmMCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.7M7zLVwLSWHUbzBWj-zrgGd69FT5hblOTKDKGIKm9xM)