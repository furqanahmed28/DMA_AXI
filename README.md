# DMA_AXI

## 1. Project Overview

This project implements a Full AXI4 Direct Memory Access (DMA) controller and a corresponding AXI Memory Slave. Transitioning from a simplified AXI-Lite interface, this system supports high-throughput bulk data transfers using AXI `INCR` bursts. The design is strictly in-order, ensuring robust transaction completion, and is configurable via an APB interface for various transfer sizes and lengths.

## 2. System Architecture

The system consists of three primary logical blocks connected via a single-master, single-slave direct interconnect:

* **APB Configuration Interface:** Acts as the control plane. It provides zero-wait-state access to memory-mapped registers, allowing a host processor to set the Source Address, Destination Address, Transfer Length, and Transfer Size (8-bit, 16-bit, or 32-bit). It also exposes a Control register (Start/Stop) and a Status register (Busy, Done, Error).
* **DMA Controller (AXI Master):** The core engine responsible for data movement. It features a 16-word internal buffer to decouple the read and write channels. The DMA automatically calculates burst lengths, ensuring no single AXI transaction exceeds the 16-beat protocol limit. It handles dynamic byte-lane steering (`WSTRB`) based on the requested transfer size and destination address alignment.
* **AXI Full Slave (Memory):** A byte-addressable SRAM block equipped with decoupled Read and Write FSMs. It enforces protocol compliance by validating AXI handshakes (`VALID`/`READY`), tracking the exact number of beats to assert `RLAST` or validate `WLAST`, and asserting `SLVERR` if any individual beat of a burst crosses the memory bounds.

## 3. Finite State Machine (FSM) Analysis

### DMA Controller FSM

The DMA Master utilizes a strictly ordered 7-state FSM to guarantee sequential transaction completion:

1. **IDLE:** Waits for the APB `Start` command. Initializes internal counters.
2. **READ_ADDR:** Issues the `ARADDR` and `ARLEN`. Long transfers are dynamically truncated to a maximum of 16 beats per burst.
3. **READ_DATA:** Captures `RDATA` into the internal buffer, waiting for `RLAST` and checking for `RRESP` errors.
4. **WRITE_ADDR:** Issues `AWADDR` and `AWLEN` matching the completed read burst.
5. **WRITE_DATA:** Streams buffered data out to the slave. Calculates and drives `WSTRB` dynamically based on byte alignment and size. Completes upon asserting `WLAST`.
6. **WRITE_RESP:** Waits for the `BVALID` handshake and logs any `BRESP` errors.
7. **UPDATE:** Decrements the remaining transfer count and increments source/destination addresses. If beats remain, it loops back to `READ_ADDR`; otherwise, it asserts the `Done` flag and returns to `IDLE`.

### AXI Slave FSMs

The memory slave splits control into an independent Read FSM and Write FSM to avoid deadlocks:

* **Write FSM:** Transitions from IDLE to ACTIVE upon an `AWVALID` handshake. It writes byte lanes into memory based on `WSTRB`. It remains ACTIVE until `WLAST` is received, verifies that the total beats match `AWLEN`, and transitions to RESP to issue a `BRESP` (OKAY or SLVERR).
* **Read FSM:** Transitions from IDLE to ACTIVE upon an `ARVALID` handshake. It combinationally prepares read data, increments its beat counter upon every `RREADY` handshake, and asserts `RLAST` strictly based on the requested `ARLEN`.

## 4. Design Decisions & Transaction Ordering Analysis

### Strictly In-Order Execution

To satisfy the "strictly in-order transaction completion" requirement, the architecture intentionally does not pipeline multiple outstanding AXI transactions. Instead, it relies on a "Read Burst -> Buffer -> Write Burst -> B-Response" execution loop. This simplifies the hardware significantly, avoids race conditions, removes the need for complex AXI ID tracking, and makes verification highly deterministic.

### Dynamic Burst Slicing (The 18-Beat Scenario)

The AXI standard limits `INCR` bursts to 16 beats. If the DMA is configured for a transfer length greater than 16 (e.g., 18 beats), the `READ_ADDR` state dynamically splits the request. It issues a maximum-length burst of 16 beats (`AWLEN/ARLEN = 15`), completes the read-store-write cycle, updates the pointers, and then issues a final 2-beat burst (`AWLEN/ARLEN = 1`) to complete the transaction.

### Byte-Lane Steering and Error Handling

The DMA controller implements dynamic data steering. For unaligned destination addresses or sub-word transfers (8-bit or 16-bit), the DMA calculates the correct byte offset and shifts the data and the `WSTRB` signal accordingly.
Furthermore, hardware safety is implemented via boundary checking. If the DMA attempts to read or write beyond the physical bounds of the Slave Memory, the Slave detects the violation at the exact beat it occurs, aborts the internal memory write, and issues a `SLVERR` (0b10) response, which the DMA subsequently registers into its APB Status register.
