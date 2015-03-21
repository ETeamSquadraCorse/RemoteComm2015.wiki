# RemoteComm2015

This is the software infrastructure needed from the car side and fixed station side to exchange voice and telemetry data.

In the next chapters will be described the specifications of the communications, the implementation details and the steps for generating the executables and launching the communication infrastructure.

## Specifications

This section describes which are the specifications that drove the implementation of the whole infrastructure.

### Voice

The vocal data exchange between car and base station uses a push-to-talk. In such a way, the channel is used in half-duplex.

The voice bandwidth chosen is the same as the telephones (4 kHz), then, the resulting sampling time for avoiding aliasing is 8 kHz.
Each sample lies on 8 bit.
Due to the language redundancy, an error handler could be useful, but is not strictly required.

The voice bandwidth will be smaller than 64 kb/s.

### Data

The vehicle generates data at a frequency of 50 Hz.
Each datum is represented on 16 bit.
The number of different car sensed values are less than 50.

An extra byte may be used as data identifier (a more flexible and robust solution than using just the data ordering).
Some redundancy data is required for error checking and maybe correction.

The maximum data bandwidth required is smaller than 100 kb/s.

The data is also stored in the car, so it is possible to reduce the data sampling frequency and to concentrate to only the most relevant information.

It is then possible to reduce the required throughput to less than 1 kb/s.

## Implementation

This section describes how the infrastructure is implemented.

### Hardware

The car will be equipped with an UDOO Quad board, running a Linux Operating System.
This board is powerful enough to satisfy all the system requirements and is flexible enough to follow a wide range of short and long-term requirement changes.

The fixed end-point will also use a Linux Operating System.

### Voice

### Data

## Usage

This section describes how to create executables from sources and how to link all the modules together to obtain a working communication infrastructure.

### Requirements

Linux Operating System.

* `make` tool;
* `g++` tool;
* `alsa` tools;

### Setup

From now on, all the folders and files paths will be written relatively to the absolute local repository path.

Inside the _CAR_ folder, run

`make`

This will generate all the required binary files.

### Execute

For simplicity and flexibility, all the binary files are executed by shell scripts.

In the _CAR_ folder, first execute and leave open the Multiplexer.sh tool:

`./Multiplexer.sh | ./Sender.sh`

Then, for generating voice data to be passed to the multiplexer, run

`./MSampler.sh | ./MFilter.out > FIFOVoice`