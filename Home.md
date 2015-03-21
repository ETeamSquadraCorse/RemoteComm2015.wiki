# RemoteComm2015

This is the software infrastructure needed from the car side and fixed station side to exchange voice and telemetry data.

In the next chapters will be described the specifications of the communications, the implementation details and the steps for generating the executables and launching the communication infrastructure.

## Specifications

This section describes which are the specifications that drove the implementation of the whole infrastructure.

### Voice


### Data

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