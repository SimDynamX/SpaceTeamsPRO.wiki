| [Home](Home#physics-and-propagation) → Timekeeping |
|------------------------------------|

### Up to date for Platform 0.16.0.

Written by Connor Jakubik.

The Space Teams Platform has special requirements for timekeeping. During a multiuser simulation, it must be possible to:

01. Change timescale to any value including zero and negative numbers.
01. Do a time-jump to any other time point.
01. Be able to represent time for any point in the relevant future and past
    - At least 1,000 years to cover past and future highly eccentric solar system object orbits.
01. 