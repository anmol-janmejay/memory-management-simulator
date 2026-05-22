# Memory Management Simulator

A browser-based operating system memory management simulator that visualizes how processes are allocated and deallocated in main memory over time. The project demonstrates fixed-size memory initialization, dynamic partitioning, best-fit allocation, process lifetime tracking, and memory release using a simple interactive interface.

## Overview

This simulator is designed as an educational tool for understanding memory allocation in operating systems. Users can submit processes with a required memory size and execution time. The simulator then attempts to place each process into memory using the **Best-Fit** strategy, updates process lifetimes every second, and automatically frees memory when a process finishes.

The memory model is implemented as a doubly linked list of memory control blocks. Each block tracks its size, allocation status, assigned process, and neighboring blocks.

## Features

- Interactive process submission with memory size and duration inputs.
- Visual memory map showing available and occupied blocks.
- Best-Fit allocation strategy for selecting the smallest suitable free block.
- Dynamic memory partitioning when a process occupies part of a larger free block.
- Automatic process countdown using a one-second simulation clock.
- Automatic deallocation when process execution time reaches zero.
- Process queue table showing process ID, size, and remaining time.
- Lightweight implementation using plain HTML, CSS, and JavaScript.

## How It Works

1. The heap starts with four memory blocks of `256K` each.
2. A user enters a process size and the number of time units it should run.
3. The process is added to the process queue.
4. On each clock tick, the simulator checks whether queued processes need allocation.
5. The Best-Fit algorithm searches for the smallest available block large enough for the process.
6. If extra space remains, the block is partitioned into an allocated block and a smaller free block.
7. Allocated processes count down once per second.
8. When a process reaches zero remaining time, its memory block is released.

## Allocation Strategy

The simulator uses **Best-Fit memory allocation**:

- It scans all available memory blocks.
- It selects the smallest block that can fit the requested process.
- It partitions the selected block when there is enough leftover memory.
- It marks the selected block as unavailable until the process completes.

This approach helps demonstrate how operating systems attempt to reduce wasted space, while also showing how fragmentation can still occur.

## Project Structure

```text
memory-management-simulator/
|-- index.html    # Main application layout and form controls
|-- style.css     # Visual styling for the simulator UI and memory blocks
|-- script.js     # Process model, heap model, allocation logic, and simulation loop
`-- README.md     # Project documentation
```

## Getting Started

No build tools or package installation are required. The project runs directly in a web browser.

### Run Locally

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in any modern browser.

You can also serve the folder with a local development server if preferred:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Usage

1. Enter a process size in kilobytes.
2. Enter the process execution time in time units.
3. Press `Enter` to submit the process.
4. Watch the memory visualization update as processes are allocated, timed, and removed.

Color meaning:

- Green blocks represent available memory.
- Red blocks represent allocated memory.

## Core Concepts Demonstrated

- Memory allocation
- Memory deallocation
- Best-Fit allocation
- Dynamic partitioning
- Memory control blocks
- Doubly linked lists
- Process queues
- Internal and external fragmentation
- Timer-based simulation loops

## Technologies Used

- HTML5
- CSS3
- JavaScript

## Current Limitations

- Free adjacent memory blocks are not merged after deallocation.
- Input validation is minimal.
- Processes that cannot fit in memory remain in the queue and are retried.
- The debug log exists in the code but is hidden in the interface.
- The UI is optimized for desktop-sized screens.

## Possible Improvements

- Add validation for empty, negative, or non-numeric inputs.
- Merge neighboring free blocks after process deallocation.
- Add support for First-Fit, Worst-Fit, and Next-Fit strategies.
- Allow users to configure total memory size and block sizes.
- Display process details directly inside allocated memory blocks.
- Add controls to pause, resume, reset, or change simulation speed.
- Improve responsive design for mobile devices.


