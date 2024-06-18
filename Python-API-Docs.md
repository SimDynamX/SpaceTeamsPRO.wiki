| [Simulation Development Workflow](Home#simulation-development-workflow) → Python API Docs |
|------------------------------------|

# `spaceteams` Python Library
We took most of the functionality that is available to sim developers in C++ and exposed it in a Python API as well. The sim developer can write a python script that is started as a Python System, where the script connects to a sim and interacts with it similarly to a C++ System.

| SCVartype in c++ | Python types in python |
| -------- | -------- |
| int8_t, int16_t, int32_t, in64_t | (numpy object) np.int8, np.int16, np.int32, np.int64 |
| uint8_t, uint16_t, uint32_t, in64_t | (numpy object) np.uint8, np.uint16, np.uint32, np.uint64|
| doubleV2, doubleV3, doubleV4 | (numpy object) np.array([]) |
| doubleM2x2, doubleM3x3, doubleM4x4, doubleM5x5, doubleM6x6 | (numpy object) np.matrix([]) |
| timestamp | datetime.datetime.fromisoformat() |
| duration | datetime.timedelta(minutes=, seconds=) |


# Link to Python API Documentation: https://simdynamx.github.io/GH-pages-test/spaceteams/SC_Compute_Server.html