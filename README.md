# eBPF-Based Memory Monitoring System

## Overview

This project is a **real-time memory monitoring system** built using **eBPF**, **Go**, and a **web-based dashboard**.
It monitors kernel-level memory events using eBPF, reports them via a local Go agent to a central Go server, and visualizes the data through a React-based web UI.

The system is designed to be:
- **Low overhead** (kernel-level tracing via eBPF)
- **Portable** (eBPF CO-RE compiled object)
- **Modular** (Agent, Server, UI separated)
- **Scalable** (centralized reporting via server)

---

## Project Structure

```
.
├── Extras/
│   └── ram_monitor.c
├── Local Agent/
│   ├── main.go
│   ├── vmlinux.h
│   └── internal/
├── Server/
│   ├── main.go
│   └── internal/
├── UI/
│   └── client/
└── README.md
```

---

## How the Project Works (Brief)

1. **eBPF Program**
   - Traces kernel memory events such as page allocation and deallocation.
   - Compiled once into `ram_monitor.o` using **CO-RE (Compile Once – Run Everywhere)**.
   - The original C source (`ram_monitor.c`) is provided in `Extras/` for reference.

2. **Local Agent**
   - Loads the precompiled eBPF object into the kernel.
   - Collects memory metrics.
   - Sends reports to the central server.

3. **Server**
   - Receives reports from agents.
   - Stores and processes data using Firebase.
   - Serves data to the UI.

4. **Web UI**
   - Displays real-time and historical memory usage.
   - Provides Admin and Local dashboards.

---

## Web UI Authentication (Predefined Credentials)

For simplicity and ease of demonstration, the web UI uses **predefined login credentials** instead of dynamic user registration or external authentication.

The credentials are hardcoded in the UI and can be modified by the user if required.

### Default Credentials

```
Admin User:
  Username: admin
  Password: admin123

Local User:
  Username: local
  Password: local123
```

These credentials allow access to:
- **Admin Dashboard**: System-wide aggregated view
- **Local Dashboard**: Local agent-specific view

⚠️ **Note:**  
This authentication mechanism is intended for **academic demonstration and controlled environments only** and should not be used in production systems.

---

## eBPF Portability Note

- The eBPF object file is **CO-RE enabled**.
- It includes `.BTF` and `.BTF.ext` sections.
- No recompilation is required across kernel versions (same architecture, BTF enabled).
- `vmlinux.h` is only required at compile time.

---

## Tested Environment

This project has been developed and tested in the following environment:

- **Operating System:** Fedora Linux
- **Kernel Version:** Linux 6.x (with BTF enabled)
- **Architecture:** x86_64
- **Go Version:** 1.21+
- **Node.js Version:** 18.x
- **npm Version:** 9.x

Other modern Linux distributions with eBPF and BTF support should also work without modification.

---

## Building and Running the Local Agent

### Prerequisites
- Linux system with eBPF support
- Root privileges
- Go (1.20+ recommended)
- Kernel with BTF enabled

### Build
```bash
cd "Local Agent"
go build -o agent
```

### Run
```bash
sudo ./agent
```

---

## Setting Up and Running the Server

### Firebase Setup

1. Create a Firebase project.
2. Download `serviceAccountKey.json`.
3. Place it at:
```
Server/serviceAccountKey.json
```

This file is intentionally excluded from version control.

### Build and Run
```bash
cd Server
go build -o server
./server
```

---

## Setting Up the Web UI

### Prerequisites
- Node.js (18+ recommended)
- npm

### Install Dependencies
```bash
cd UI/client
npm install
```

### Start UI
```bash
npm start
```

The UI will be available at:
```
http://localhost:3000
```

---

## Reference eBPF Source

The file below contains the exact eBPF logic used to build the object file:
```
Extras/ram_monitor.c
```

---

## Security Notes

- Firebase credentials are not committed.
- UI authentication is predefined for demonstration purposes.
- Kernel verifier ensures eBPF safety.
- Minimal kernel overhead due to event-driven tracing.

---

## License

See the `LICENSE` file for details.
