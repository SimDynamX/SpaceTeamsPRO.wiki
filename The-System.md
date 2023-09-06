| [The Fundamentals](Home#the-fundamentals) → The System |
|------------------------------------|

Up to date for Platform 0.7.3.

Written by Connor Jakubik.

SpaceCRAFT Compute is distributed publicly with certain C++ core code header files available, which allows users to integrate their System code directly with the server for maximum performance. Systems are subclasses of SpaceCRAFT's [System class](../blob/master/Compute_Server/server/System.h). Before running the simulation, Systems are compiled into dynamically linked libraries, then used to create System Instances according to what is specified in a Sim Config file.