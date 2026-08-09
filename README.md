markdown
# 🧊 HyperVault

<div align="center">

Hypervisor-based hidden memory dumper for Windows 10/11 x64

*Ring -1 rootkit · EPT Shared Memory · Undetectable LSASS dump*

[![Version](https://img.shields.io/badge/version-1.0.0-darkred.svg)]()
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)]()
[![Status](https://img.shields.io/badge/status-active%20development-orange.svg)]()

</div>

---

## 📖 Overview

HyperVault is an offensive security research tool — a thin hypervisor rootkit that operates at Ring -1, below the operating system kernel. It provides full control over guest memory while remaining invisible to EDR, antivirus, and the OS itself.

Born from red team operations, its primary goal is undetectable credential dumping from LSASS memory.

---

## ⚙️ How It Works

1. VMXON — HyperVault turns the OS into a guest.
2. EPT (Extended Page Tables) — a second layer of address translation controlled by the rootkit. The guest sees what HyperVault wants it to see.
3. EPT Shared Memory — a covert channel between a user-mode agent (Ring 3) and the hypervisor (Ring -1). The agent writes commands to normal memory. The hypervisor intercepts the write via EPT Violation, executes the command, and places results in the same buffer. No handles. No network traffic. No privileged instructions. Just mov.
4. LSASS Dump — the hypervisor walks LSASS page tables directly through the guest's CR3, reads physical memory via EPT, and copies credentials to the agent. No OpenProcess. No ReadProcessMemory. No ETW events. EDR sees zeroes. The agent reads passwords.
5. Anti-Detection — CPUID hypervisor bit cleared, VMX-specific MSRs hidden behind #GP, TSC offset compensation for timing attacks, VMCS and EPT structures encrypted at rest.

---

## 🧩 Architecture

| Component | Description |
|-----------|-------------|
| HyperVault Driver | Kernel driver (.sys) that enables VMX, sets up EPT, handles VM-Exits |
| EPT Subsystem | Extended Page Tables for memory hiding, hooking, and shared channel |
| Channel Protocol | EPT Violation-based communication between agent and hypervisor |
| Dump Engine | Direct guest page table walker for LSASS memory extraction |
| Anti-Detection | CPUID filter, MSR trap, TSC compensation, structure encryption |
| Manager | User-mode tool for driver installation, startup, and status |
| Agent | User-mode tool for sending commands and receiving dumps |

---

## 🚀 Quick Start

### Prerequisites

- Windows 10/11 x64
- Intel VT-x or AMD-V enabled in BIOS
- Visual Studio 2022+ with Windows Driver Kit
- Test signing mode enabled

### Enable Test Mode

bcdedit /set testsigning on
bcdedit /set nointegritychecks on
### Build & Deploy

Build scripts are provided for driver compilation, test certificate generation, and signing. The Manager handles installation, startup, and status checks with a single keystroke.

---

## 📋 Roadmap

| Version | Features |
|---------|----------|
| v1.0 | Driver load/unload, VMXON/VMXOFF, Manager UI, environment checks |
| v1.1 | EPT identity mapping, CPUID/MSR VM-Exit handlers, basic anti-detection |
| v1.2 | EPT Shared Memory channel, agent-hypervisor communication protocol |
| v2.0 | Hidden LSASS dump via direct page table walk, full anti-detection suite |
| v2.x | Process hiding, file hiding, registry hiding, network concealment |

---

## 🛡️ Detection Vectors & Countermeasures

| Detection Vector | Countermeasure |
|------------------|----------------|
| CPUID hypervisor bit (leaf 0x1, ECX bit 31) | Filtered in VM-Exit handler |
| VMX MSR access (0x480–0x485) | #GP injected on RDMSR |
| TSC timing analysis | Offset compensation in VMCS |
| VMCS/EPT signature scan in physical memory | AES-XTS encryption of hypervisor structures |
| EPT Violation timing side-channel | Single-instruction access window via Monitor Trap Flag |
| OpenProcess / ReadProcessMemory hooks | Never called — direct physical memory read through EPT |
| ETW / Event Log traces | No suspicious API calls, no handle creation |

---

## ⚠️ Disclaimer

This tool is intended exclusively for authorized security research, red team assessments, and educational purposes. The author assumes no liability for any misuse, damage, or illegal activity. Always obtain explicit written permission before testing on any system you do not own or are not authorized to access.

---

## 📚 References

- [Intel Software Developer Manual, Volume 3C — VMX Instructions](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [HyperPlatform by Satoshi Tanda](https://github.com/tandasat/HyperPlatform)
- [The Rootkit Arsenal — Bill Blunden](https://www.amazon.com/Rootkit-Arsenal-Escape-Evasion-Corners/dp/144962636X)
- [Mitre ATT&CK T1003.001 — LSASS Memory Dump](https://attack.mitre.org/techniques/T1003/001/)

---

<div align="center">
<b>Made with ☕ and unconditional jumps</b>
</div>
