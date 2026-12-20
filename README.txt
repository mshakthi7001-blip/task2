## Task 2 – Simulate Firmware

### Objective
Implemented a Python-based simulated firmware system to read sensor records and compare readings against predefined thresholds.

### Input
- practicedata.csv (24 mock records)
- data-dictionary.csv

### Firmware Logic
- Value <= Threshold: NORMAL
- Value > Threshold: ALERT
- Missing or invalid input: INVALID
- Negative readings or thresholds: INVALID (documented simulation constraint)

### Additional Output Fields
- simulated_read
- firmware_state
- firmware_message

### Validation
- T01: Normal sensor reading – PASS
- T02: Missing sensor value – PASS
- T03: Negative sensor reading – PASS

### Output Files
- firmware-output.csv
- firmware-test-output.csv

### Tools Used
Python, VS Code and Microsoft Excel.

### Limitations
This is a software-based simulation using fictional practice data. No physical sensors or embedded hardware are connected.