# Autonomous Airport Ground Services

Schedules airport tasks (runway clearance, refueling, etc.) using FCFS, SJF, RR, Priority, EDF, and Banker's for resource management. Visualized via an interactive website.

## Overview
Manages tasks T1–T5 with resources R1–R5, comparing scheduling algorithms and ensuring deadlock-free operations.

## Tasks
- T1: Runway Clearance (R1)
- T2: Refueling (R2)
- T3: Baggage (R3)
- T4: Boarding (R4)
- T5: Maintenance (R5)

## Scheduling
- FCFS: TAT=12
- SJF: TAT=13
- RR: TAT=14.8
- Priority: TAT=12.2
- EDF: TAT=11.4

## Resources
- **Banker's**: Safe sequence: T1→T5→T3→T4→T2
- **RAG**: Deadlock: T1→R2→T2→R1→T1

## Plan
Priority for urgent tasks, EDF for others, Banker's for safety.

## Installation
1. Clone the repo:
   ```bash
   git clone <repo-url>