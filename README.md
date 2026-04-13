**APB-UART  Verification using UVM**

Overview

This project focuses on the design verification of an APB-based UART (16550-compatible) using a UVM-based constrained-random methodology.
The verification emphasizes protocol correctness, functional validation of UART data paths, interrupt prioritization, and robust error handling.


## Verification Objectives

* Validate APB register interface correctness
* Ensure accurate baud rate generation
* Verify interrupt priority encoding (IIR)
* Validate error detection using LSR
* Test full-duplex and half-duplex communication
* Ensure data integrity across FIFO boundaries


## Verification Strategy

### Methodology

* UVM-based layered architecture
* Constrained-random stimulus generation
* Functional coverage-driven verification
* Self-checking scoreboard

### Approach

* Directed tests for basic functionality
* Constrained-random tests for stress and corner cases
* Assertions for protocol correctness
* Coverage closure as exit criteria


## Testbench Architecture

Top
└── Test
└── Environment (env)
├── APB Agent
│    ├── Driver
│    ├── Monitor
│    └── Sequencer
├── UART Agent (VIP)
│    ├── Driver
│    ├── Monitor
│    └── Sequencer
├── Scoreboard
└── Coverage Collector

### Components
APB Agent

* Drives register read/write operations
* Handles APB protocol timing (IDLE → SETUP → ACCESS)

UART Agent

* Simulates external UART behavior
* Drives TX/RX signals
* Injects error conditions

Scoreboard
* Compares expected vs actual data
* Validates interrupt generation and data integrity


## APB Protocol Verification

The APB state machine is verified using three phases:

IDLE

* PSEL = 0
* PENABLE = 0

SETUP

* PSEL = 1
* Address and control signals are driven

ACCESS

* PENABLE = 1
* Transfer completion

Assertions ensure:

* PENABLE follows PSEL correctly
* No illegal state transitions
* Signal stability during ACCESS phase

## Key Test Scenarios

Functional Tests

* Register read/write (LCR, IER, FCR, DLL/DLM)
* Baud rate configuration verification

Data Path Tests

* Half-duplex communication
* Full-duplex concurrent transmission

Error Injection Tests

* Parity error
* Framing error
* Overrun error (FIFO overflow)
* Break interrupt

Interrupt Tests

* Verification of priority order:
  Line Status > RX > Timeout > TX



## Corner Cases Covered

* FIFO full and empty boundary conditions
* Back-to-back APB transactions
* Reset during active transfer
* Simultaneous TX and RX operations
* Invalid register configurations
* Timeout without data read


## Functional Coverage

Coverage Goals

* Greater than 95 percent functional coverage
* Complete coverage of critical features

Covergroups

LCR Coverage

* Word lengths: 5, 6, 7, 8 bits
* Stop bits: 1 and 2
* Parity: enabled and disabled

IIR Coverage

* All interrupt types triggered and observed

LSR Coverage

* All error status bits verified



## Assertions (SVA)

* APB protocol compliance
* Stable signals during ACCESS phase
* FIFO overflow and underflow detection
* Correct interrupt generation


## Results

* Achieved high functional coverage above 95 percent
* All major functional scenarios verified
* Stable behavior under constrained-random and stress testing

