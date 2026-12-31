# Practical Lab 01: Computer Fundamentals

**Lesson:** What Is a Computer?  
**Learning Path:** Computer Fundamentals  
**Scenario:** Brightwater Clinic (Fictional)  
**Environment:** Browser-based simulated Linux terminal  
**Hostname:** `bw-srv-01`  
**Status:** Completed

---

## 1. Lab Objectives

The purpose of this practical exercise was to:

- Read system handover notes.
- Inspect a device inventory stored in CSV format.
- Identify general-purpose and embedded devices.
- Count embedded devices using Linux commands.
- Find an embedded device connected to the office network.
- Filter application logs to identify rejected input.
- Record security observations in a text file.

## 2. Lab Environment

The exercise used a simulated Linux terminal running inside a browser.

| Item | Details |
|---|---|
| System | `bw-srv-01` |
| User | `analyst` |
| Initial directory | `/home/analyst` |
| Inventory file | `inventory/devices.csv` |
| Application log | `/var/log/portal/app.log` |
| Findings file | `~/audit-notes.txt` |

**Note:** This was a practice simulation, not a real medical organization's infrastructure.

## 3. Practical Tasks and Commands

### Task 1: Read the handover notes

**Command:**

```bash
cat notes.txt
```

**Purpose:** Displays the contents of `notes.txt`.

**Observation:** The IT lead requested an inventory review, hardware and firmware inspection, and identification of unusual running processes.

### Task 2: Inspect the device inventory

**Commands:**

```bash
cd inventory/
ls
cat devices.csv
```

**Purpose:**
- `cd inventory/` enters the inventory directory.
- `ls` lists the available files.
- `cat devices.csv` displays the inventory records.

**Observation:** The inventory contained eight devices, including servers, desktop computers, laptops, a router, a printer, a thermostat, a security camera, and a badge reader.

### Task 3: Count embedded devices

**Command:**

```bash
grep -c embedded devices.csv
```

**Purpose:**
- `grep` searches for matching text.
- `-c` displays the number of matching lines.
- `embedded` is the search pattern.
- `devices.csv` is the input file.

**Output:**

```text
5
```

**Observation:** Five devices were classified as embedded systems.

### Task 4: Identify an embedded device on the office network

**Command:**

```bash
grep embedded devices.csv | grep office
```

**Purpose:**
- The first `grep` selects embedded-device records.
- `|` passes the output to the next command.
- The second `grep` filters records containing `office`.

**Output:**

```text
bw-thermo-01,smart thermostat,embedded,office
```

**Observation:** `bw-thermo-01`, the smart thermostat, was connected to the office network.

**Security implication:** An embedded device on the office network may expose internal systems to additional risk if network access is not properly restricted.

### Task 5: Find rejected application inputs

**Command:**

```bash
grep REJECTED /var/log/portal/app.log
```

**Purpose:** Filters the application log to display entries containing `REJECTED`.

**Observed events:**

| Timestamp (UTC) | Source IP | Form | Reason |
|---|---|---|---|
| 09:14:37 | 203.0.113.77 | Login | Username exceeded 64 characters |
| 09:14:52 | 203.0.113.77 | Login | Username contained forbidden characters |
| 09:15:03 | 203.0.113.77 | Search | Query exceeded 200 characters |

**Observation:** Three rejected requests originated from the same source IP address.

**Security implication:** Repeated rejected inputs may indicate probing of application input-handling controls. Additional log analysis is required before determining whether the activity was malicious.

### Task 6: Record the findings

**Command:**

```bash
echo "Findings: bw-thermo-01 (embedded) on office network. Portal rejected 3 inputs from 203.0.113.77 on 09:14 UTC." >> ~/audit-notes.txt
```

**Purpose:**
- `echo` prints the supplied text.
- `>>` appends the text to a file without overwriting its existing contents.
- `~/audit-notes.txt` is the destination file.

**Observation:** The initial findings were appended to the audit notes.

---

## 4. Final Results

| Check | Result |
|---|---|
| Total inventory devices | 8 |
| General-purpose devices | 3 |
| Embedded devices | 5 |
| Embedded device on office network | `bw-thermo-01` |
| Rejected application requests | 3 |
| Source IP | `203.0.113.77` |
| Findings recorded | `audit-notes.txt` |

## 5. Security Recommendations

1. Review the network placement of `bw-thermo-01`.
2. Move the thermostat to a dedicated IoT VLAN if appropriate.
3. Restrict unnecessary communication between IoT devices and office systems.
4. Review related patient portal logs for successful requests from the same source.
5. Preserve relevant logs for further investigation.

## 6. What I Learned

- How to navigate directories using `cd`.
- How to inspect files using `cat`.
- How to list directory contents using `ls`.
- How to search and count matching records using `grep`.
- How to combine commands using pipes.
- How to append investigation notes using `echo` and `>>`.
- How basic Linux command-line operations support inventory review and log analysis.

## 7. Lab Limitations

- The environment was simulated.
- The IP address and organization were part of the fictional exercise.
- The lab demonstrated rejected inputs, not a confirmed successful attack.
- Hardware, firmware, and running-process inspection were listed in the handover notes but were not completed in the supplied six practical tasks.

---

**Lab completed:** Yes  
**Related lesson:** [What Is a Computer?](../README.md)

**PHANTOM | SOC Analyst Learning Journey**
