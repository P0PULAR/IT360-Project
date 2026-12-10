# IT360 Project: Hardware Scraper

A PowerShell tool that collects a Windows machine's hardware details for digital forensics. Built for IT360 (Fall 2025).

> **Status:** early stage. The repository has its folder layout so far, and the script is still to be written. Sections marked *planned* describe what the tool is meant to do, not what it does yet.

## What it does

Run on a Windows system, the scraper gathers a snapshot of that machine's hardware and saves it as a report. An investigator can then:

- document a machine as it was found,
- compare it with an earlier snapshot to spot swapped or added parts,
- link storage devices and USB drives back to the machine they were used on.

### Information collected *(planned)*

| Area | Details | Source |
| --- | --- | --- |
| System | Manufacturer, model, serial number, hostname | `Win32_ComputerSystem`, `Win32_BIOS` |
| BIOS / firmware | Vendor, version, release date | `Win32_BIOS` |
| Processor | Name, cores, threads, clock speed | `Win32_Processor` |
| Memory | Each module's size, speed, maker, serial | `Win32_PhysicalMemory` |
| Storage | Disks, models, serials, sizes, partitions | `Win32_DiskDrive`, `Win32_LogicalDisk` |
| Network | Adapters, MAC addresses, IP settings | `Win32_NetworkAdapterConfiguration` |
| USB history | Devices that have been connected | Registry: `HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR` |
| Operating system | Version, build, install date, last boot | `Win32_OperatingSystem` |

## Requirements

- Windows 10 or 11
- Windows PowerShell 5.1 or PowerShell 7+
- An administrator prompt (some serial numbers and registry keys are readable only by admins)

No extra modules are needed; everything comes from the CIM/WMI classes and registry built into Windows.

## Getting started

```powershell
git clone https://github.com/P0PULAR/IT360-Project.git
cd IT360-Project
```

Running the scraper *(planned; the script name may change)*:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scraper.ps1 -OutputPath .\data
```

The report would be written to `data\` as `<hostname>_<date>.json` (and/or `.csv`).

## Project layout

```
IT360-Project/
├── data/              # Collected reports go here
├── docs/              # Project write-ups, notes and diagrams
├── requirements.txt   # Empty for now
└── README.md
```

## Forensic notes

- The scraper only **reads** system information; it changes no settings or files outside its output folder.
- Running any tool on a live machine leaves traces (event logs, prefetch). Record when and how the scraper was run as part of your chain of custody.
- Hashing each report (`Get-FileHash -Algorithm SHA256`) after it's made shows it hasn't changed since.

## Contributors

- [P0PULAR](https://github.com/P0PULAR)

<!-- Add teammates here -->

## License

Made as coursework for IT360. No license has been chosen yet.
