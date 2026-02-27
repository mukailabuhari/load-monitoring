# Electrical Load Monitoring System

A simple C++ program to register household appliances, calculate their monthly energy consumption, and generate billing summaries.  
This project demonstrates file I/O, input validation, persistence, and basic energy cost calculations.

## Features
- Register appliances with name, power rating, and daily usage hours
- Validate inputs (no empty names, positive power, hours between 0–24)
- Save and load appliance data from file
- Search and remove appliances
- Generate billing summary with total monthly energy and cost
- Export billing summary to text file
- (Optional upgrade) Export billing summary to CSV for analysis

## Usage
1. Compile the program:
   ```bash
   g++ main.cpp -o load_monitor
