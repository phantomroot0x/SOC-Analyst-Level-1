# Practical Lab — What Is a Computer?

**Learning Path:** SOC Analyst Level 1  
**Module:** Computer Fundamentals  
**Lesson:** 01 — What Is a Computer?  
**Lab Environment:** Simulated Linux environment  
**Scenario:** Brightwater Clinic — Basic System and Device Audit  
**Author:** Muhammad Zubair (PHANTOM)  
**GitHub:** [phantomroot0x](https://github.com/phantomroot0x)  
**LinkedIn:** [Muhammad Zubair](https://www.linkedin.com/in/muhammad-zubair-a30395309/)

---

## 1. Lab Overview

This practical exercise introduces basic Linux command-line operations through a simulated security audit scenario.

The scenario takes place at **Brightwater Clinic**, where a basic audit is performed on a server and its connected devices.

The exercise focuses on identifying general-purpose computers and embedded systems, reviewing application logs, filtering relevant records, and documenting findings.

The practical work demonstrates how basic Linux commands can support system inventory checks and preliminary security investigations.

## 2. Scenario

Brightwater Clinic uses a mixture of general-purpose computers and embedded devices.

The environment includes:

- A file and patient-portal server.
- Reception and doctor workstations.
- A router and firewall.
- A network printer.
- A smart thermostat.
- A security camera.
- A door badge reader.

During the audit, the analyst is asked to inspect the available device inventory and review rejected application input events recorded in the patient portal logs.

The audit is performed on the simulated server:

`bw-srv-01`

The objective is to identify the devices, determine which systems are embedded, review rejected requests, and document the observations.

## 3. Lab Objectives

By completing this exercise, you should be able to:

- Navigate Linux directories.
- Read files using the terminal.
- Inspect a CSV device inventory.
- Count matching records using `grep`.
- Filter records using multiple search conditions.
- Use pipes to pass command output between commands.
- Search application logs for specific events.
- Append investigation notes to a file.
- Identify embedded devices in an inventory.
- Interpret rejected application input events cautiously.
- Document findings in a structured format.

## 4. Lab Environment

| Item | Details |
|---|---|
| Organization | Brightwater Clinic |
| Target server | `bw-srv-01` |
| Operating environment | Simulated Linux environment |
| Inventory file | `inventory/devices.csv` |
| Application log | `/var/log/portal/app.log` |
| Findings file | `~/audit-notes.txt` |
| Main objective | Device inventory review and application log inspection |

**Note:** This is a simulated educational lab. The hostnames, inventory, and application events are part of the provided exercise, not evidence from a real healthcare organization.

## 5. Tools and Commands Used

The exercise uses basic Linux command-line utilities:

| Command | Purpose |
|---|---|
| `cat` | Display file contents |
| `cd` | Change the current directory |
| `ls` | List directory contents |
| `grep` | Search text for matching patterns |
| `grep -c` | Count matching lines |
| `|` | Pass output from one command to another |
| `echo` | Print text to standard output |
| `>>` | Append output to a file |

For command syntax, explanations, and examples, see:

[Linux Commands Reference](commands.md)

## 6. Practical Walkthrough

### Task 1 — Read the Initial Instructions

**Objective:** Read the instructions provided in the simulated environment before beginning the audit.

Command:

```bash
cat notes.txt
```

**Explanation:**

The `cat` command displays the contents of a file in the terminal.

The file `notes.txt` contains the initial instructions for the exercise.

The instructions request an audit of the available environment, including device inventory information and other system details.

The requested audit areas include:

- Device inventory.
- Hardware information.
- Firmware information.
- Running processes.

The exercise also instructs the analyst to save findings in:

```text
~/audit-notes.txt
```

**Important:** The supplied tasks do not demonstrate completion of every requested audit area. In particular, hardware specifications, firmware details, and running processes are not independently inspected in the six tasks documented here.

### Task 2 — Navigate to the Inventory Directory

**Objective:** Locate and inspect the device inventory.

Commands:

```bash
cd inventory/
ls
cat devices.csv
```

**Explanation:**

1. `cd inventory/` changes the current working directory to `inventory`.
2. `ls` displays the files available in that directory.
3. `cat devices.csv` displays the device inventory.

The inventory contains eight devices.

**Observed inventory:**

| Hostname | Description | Type | Network/Location |
|---|---|---|---|
| `bw-srv-01` | File and patient-portal server | general-purpose | servers |
| `bw-desk-02` | Reception desktop PC | general-purpose | office |
| `bw-lap-07` | Doctor laptop | general-purpose | office |
| `bw-rtr-01` | Router and firewall | embedded | servers |
| `bw-prn-01` | Network printer | embedded | iot |
| `bw-thermo-01` | Smart thermostat | embedded | office |
| `bw-cam-03` | Security camera | embedded | iot |
| `bw-badge-01` | Door badge reader | embedded | iot |

**Initial observation:**

The inventory contains both general-purpose computers and embedded devices.

### Task 3 — Count Embedded Devices

**Objective:** Determine how many devices in the inventory are classified as embedded.

Command:

```bash
grep -c embedded devices.csv
```

**Explanation:**

- `grep` searches text for a specified pattern.
- `-c` counts the number of matching lines.
- `embedded` is the search pattern.
- `devices.csv` is the input file.

**Observed output:**

```text
5
```

**Result:**

Five devices are classified as embedded systems.

### Task 4 — Identify Embedded Devices Located in the Office

**Objective:** Find embedded devices whose location/category field is `office`.

Command:

```bash
grep embedded devices.csv | grep office
```

**Explanation:**

This command uses a pipe (`|`) to pass the output of the first `grep` command into the second `grep` command.

The first command filters records containing `embedded`.

The second command further filters those results to records containing `office`.

**Observed output:**

```text
bw-thermo-01,smart thermostat,embedded,office
```

**Result:**

The smart thermostat `bw-thermo-01` is the embedded device identified in the office category.

### Task 5 — Review Rejected Application Events

**Objective:** Search the patient portal application log for rejected input events.

Command:

```bash
grep REJECTED /var/log/portal/app.log
```

**Explanation:**

- `grep` searches the specified log file.
- `REJECTED` is the pattern used to identify rejected events.
- `/var/log/portal/app.log` is the application log being inspected.

**Observed output:**

```text
2026-11-06T09:14:37Z REJECTED src=203.0.113.77 form=login reason="username longer than 64 characters"
2026-11-06T09:14:52Z REJECTED src=203.0.113.77 form=login reason="username contains forbidden characters"
2026-11-06T09:15:03Z REJECTED src=203.0.113.77 form=search reason="query longer than 200 characters"
```

**Initial observations:**

Three rejected input events were recorded.

All three records contain the same source IP address:

`203.0.113.77`

The rejected input involved:

1. A login username longer than 64 characters.
2. A login username containing forbidden characters.
3. A search query longer than 200 characters.

**Security interpretation:**

These events indicate that the application rejected input that did not meet its configured requirements.

Repeated rejected requests from the same source may justify further investigation, particularly if similar activity continues or appears across other logs.

However, these three records alone do not establish malicious intent, a successful exploitation attempt, or a compromised system.

**Important IP address note:**

`203.0.113.77` belongs to the `203.0.113.0/24` range, known as TEST-NET-3. This address range is reserved for documentation and examples.

Therefore, it should not be treated as a real attacker IP address or used for real-world attribution.

### Task 6 — Save the Investigation Notes

**Objective:** Append the key observations to the requested audit notes file.

Command:

```bash
echo "Findings: bw-thermo-01 (embedded) on office network. Portal rejected 3 inputs from 203.0.113.77 on 09:14 UTC." >> ~/audit-notes.txt
```

**Explanation:**

- `echo` prints the supplied text.
- The quoted text contains the findings being documented.
- `>>` appends the output to an existing file instead of replacing its contents.
- `~/audit-notes.txt` refers to the audit notes file in the current user's home directory.

**Recorded note:**

```text
Findings: bw-thermo-01 (embedded) on office network. Portal rejected 3 inputs from 203.0.113.77 on 09:14 UTC.
```

**Result:**

The observation was appended to the audit notes file as instructed by the exercise.

---

## 7. Lab Results Summary

| Check | Result |
|---|---|
| Total devices identified | 8 |
| General-purpose computers | 3 |
| Embedded devices | 5 |
| Embedded devices in the office category | 1 |
| Identified office embedded device | `bw-thermo-01` |
| Rejected application events | 3 |
| Source IP in the simulated log | `203.0.113.77` |
| Affected application forms | `login`, `search` |
| Findings recorded | `~/audit-notes.txt` |

## 8. Security Analysis

### 8.1 Device Inventory

The inventory contains eight devices, divided into three general-purpose systems and five embedded systems.

Embedded devices deserve attention because they may have limited management interfaces, specialized firmware, fewer available security controls, or less visibility in monitoring systems.

The identified office thermostat is:

`bw-thermo-01`

A real security audit should also verify:

- Firmware version.
- Vendor support status.
- Default credentials.
- Authentication configuration.
- Exposed network services.
- Network segmentation.
- Device communication patterns.

These checks are recommended follow-up work; they were not completed by the six tasks in this exercise.

### 8.2 Application Log Events

The application rejected three requests because they did not satisfy the configured input requirements.

Potential security considerations include:

- Repeated requests with invalid input.
- Unusually long usernames or search queries.
- Attempts to bypass application validation.
- Possible automated probing.

However, the available log entries do not show whether the requests were part of a malicious activity pattern.

Further investigation in a real environment would require additional evidence, such as:

- Authentication success and failure records.
- Web server access logs.
- Request paths and HTTP methods.
- User-agent information.
- Request frequency over a longer period.
- Related endpoint or network telemetry.
- Application security alerts.

### 8.3 Defensive Recommendations

For embedded devices:

1. Change default credentials.
2. Apply supported firmware updates.
3. Restrict administrative access.
4. Disable unnecessary services.
5. Use network segmentation where appropriate.
6. Monitor unexpected communication.

For web applications:

1. Enforce server-side input validation.
2. Use parameterized SQL queries.
3. Apply context-aware output encoding.
4. Implement suitable request-size limits.
5. Monitor repeated rejected requests.
6. Use appropriate rate limiting and authentication controls.
7. Retain application logs for investigation.

## 9. Limitations of This Exercise

The exercise provides a limited simulated view of a system audit.

The documented tasks establish that:

- The device inventory was read.
- The number of embedded devices was counted.
- An embedded office device was identified.
- Three rejected application events were found.
- A short finding was appended to the audit notes.

The documented tasks do not establish that:

- Hardware specifications were collected.
- Firmware versions were verified.
- Running processes were inspected.
- A real attack was confirmed.
- An attacker was identified.
- A vulnerability was exploited.
- A system was compromised.
- The full security posture of Brightwater Clinic was assessed.

Distinguishing observed evidence from assumptions is an important investigation skill.

## 10. Skills Practised

This exercise provided introductory practice with:

- Linux directory navigation.
- File inspection.
- CSV inventory review.
- Text filtering.
- Pattern matching.
- Command pipelines.
- Application log analysis.
- Basic asset classification.
- Investigation note-taking.
- Evidence-based security interpretation.

These skills are foundational for later SOC activities such as log analysis, endpoint monitoring, threat detection, and incident investigation.

## 11. Related Documentation

- [Lesson Theory](../README.md)
- [Linux Commands](commands.md)
- [Investigation Findings](findings.md)

## 12. Screenshots and Evidence

Screenshots may be added to the `screenshots/` directory to demonstrate the actual lab work.

Recommended evidence:

1. Initial instructions displayed using `cat notes.txt`.
2. Device inventory displayed using `cat devices.csv`.
3. Embedded device count using `grep -c`.
4. Office embedded device identified using the pipe command.
5. Rejected application events displayed from the log.
6. Final investigation note appended to `audit-notes.txt`.

Only include screenshots that genuinely represent the work performed. Do not create screenshots of simulated results and present them as real system evidence.

## 13. Author

**Muhammad Zubair — PHANTOM**

Computer Science Student | Cybersecurity | SOC Operations | Network Security | DFIR

- GitHub: [phantomroot0x](https://github.com/phantomroot0x)
- LinkedIn: [Muhammad Zubair](https://www.linkedin.com/in/muhammad-zubair-a30395309/)

---

*This lab documentation is part of my SOC Analyst Level 1 learning journey. It records the practical tasks, observed outputs, and security interpretations from an educational simulation.*
