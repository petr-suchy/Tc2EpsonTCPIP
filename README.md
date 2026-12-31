# Tc2EpsonTCPIP

A TwinCAT 2 Structured Text example for communicating with an Epson robot controller over TCP/IP.

The PLC acts as a TCP client and exchanges cyclic, human-readable telegrams with the robot application. The communication function block handles the transport and application protocol, while a separate movement function block provides a PLC-style command interface for moving to numbered robot positions.

## Architecture

```mermaid
flowchart LR
    subgraph PLC["TwinCAT 2 PLC"]
        direction TB
        MAIN["MAIN<br/>Application example"]
        MOVE["FB_EpsonTCPIPMove<br/>Command state machine"]
        OUT["sEpsonTCPIPSendData<br/>Command and parameters"]
        IN["sEpsonTCPIPRecvData<br/>Status and diagnostics"]
        CON["FB_EpsonTCPIPConnection<br/>TCP client and telegram handling"]
        MAIN -->|"Execute / target position"| MOVE
        MOVE -->|"Busy / done / error"| MAIN
        MOVE --> OUT
        OUT --> CON
        CON --> IN
        IN --> MOVE
    end
    subgraph ROBOT["Epson robot controller"]
        SERVER["Robot application<br/>TCP server"]
    end
    CON -->|"CMD telegram"| SERVER
    SERVER -->|"Response telegram"| CON
```

The robot-side TCP server is required for communication but its implementation is not included in this repository.

## Function blocks

| Component | Responsibility |
| --- | --- |
| [`FB_EpsonTCPIPConnection`](FB_EpsonTCPIPConnection.pou) | Opens and closes the TCP connection, serializes outgoing data, parses responses, monitors communication and reconnects after failures. |
| [`FB_EpsonTCPIPMove`](FB_EpsonTCPIPMove.pou) | Executes a movement command using a rising-edge trigger and a ready/completion handshake. Reports busy, done and error states. |
| [`sEpsonTCPIPSendData`](sEpsonTCPIPSendData.dut) | Outgoing command number, position number, override, velocity, acceleration, XYZ offsets and eight application parameters. |
| [`sEpsonTCPIPRecvData`](sEpsonTCPIPRecvData.dut) | Incoming command number, position number, command state, XYZ position, eight application parameters, error code and error message. |
| [`eEpsonTCPIPCommandState`](eEpsonTCPIPCommandState.dut) | Defines the command states: undefined, busy, done and error. |
| [`MAIN`](MAIN.pou) | Example integration of both function blocks. |

## Communication protocol

The application protocol uses comma-separated text fields terminated by CRLF. Two independent counters distinguish transport-level exchanges from robot commands:

- **Telegram number:** The PLC waits for a response with the matching telegram number before preparing the next telegram.
- **Command number:** Identifies a robot command across multiple communication cycles.

Outgoing telegrams begin with `CMD` and contain the telegram number, command number, position number, motion parameters, XYZ offsets and eight application-specific parameters. Responses contain the corresponding telegram and command numbers, command state, position data, application parameters and diagnostics.

XYZ values and application parameters are multiplied by 1000 when serialized for transmission and divided by 1000 when decoded from the response.

The connection block provides connection and communication-alive indicators, an initial-response timeout, a communication watchdog, automatic reconnection and an estimate of the telegram cycle time.

## Movement command

The movement function block exposes a conventional `bExecute`, `bBusy`, `bDone` and `bError` interface. It waits for the robot to be ready, issues a new command number, and monitors the returned command number, command state and position number to determine completion. A timeout or reported error terminates the operation.

## Project notes

- **PLC environment:** Beckhoff TwinCAT 2, Structured Text.
- **Dependencies:** TwinCAT system and TCP/IP socket function blocks; see [LibraryList.lim](LibraryList.lim).
- **Example task interval:** 10 ms, as defined in [TaskConfiguration.tco](TaskConfiguration.tco).
- **Example endpoint:** The IP address and TCP port are configurable in `MAIN`.
- **Project format:** Exported TwinCAT PLC objects and project configuration files.

A compatible Epson robot-side application implementing the same protocol is needed to run the example end to end.

## Limitations

This repository contains the PLC-side example only. It does not include automated tests or a robot-side implementation. Communication-loss handling, command recovery, parameter validation and behavior after reconnection should be verified before use in a production application.

The TCP communication and command interface is not a safety-rated robot control system and must not replace independent safety functions or protective measures.
