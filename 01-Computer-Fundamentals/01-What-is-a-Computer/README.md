# Lesson 01: What Is a Computer?

**Learning Path:** Computer Fundamentals  
**Course:** SOC Analyst Level 1  
**Topic:** Introduction to Computers and Information Processing  
**Practical Environment:** Simulated Linux Terminal  
**Scenario:** Brightwater Clinic (Fictional)

---

## 1. Learning Objectives

After completing this lesson, I should be able to:

- Define a computer and explain how it processes data.
- Describe the four stages of the IPOS cycle.
- Differentiate between hardware and software.
- Identify general-purpose computers and embedded systems.
- Explain the relationship between embedded systems and IoT.
- Use basic Linux commands to inspect files, filter information, and identify security-relevant findings.

## 2. What Is a Computer?

A computer is an electronic device that accepts data, processes it according to instructions, and produces an output. It can also store data for future use.

Computers operate using binary data, represented by bits (`0` and `1`).

Examples include:

- Desktop computers and laptops
- Smartphones and servers
- Routers and network printers
- Smart cameras and thermostats

**Cybersecurity perspective:** A computer is a system that processes data. Attackers may attempt to provide malicious input, exploit software vulnerabilities, or gain unauthorized access to data and system resources. Defenders must understand how data enters, gets processed, is stored, and leaves a system.

## 3. The IPOS Cycle

IPOS represents the four fundamental stages of information processing:

| Stage | Description | Example |
|---|---|---|
| Input | Data enters the system. | Entering a username and password. |
| Processing | The CPU executes instructions and processes data. | A server verifies login credentials. |
| Output | The system presents or sends the result. | Displaying an account dashboard. |
| Storage | Data is retained for future use. | Saving login records in a log file. |

**Example: Bank login**

1. Input: The user submits login credentials.
2. Processing: The server verifies the submitted credentials against securely stored authentication data.
3. Output: The application displays the login result.
4. Storage: The system may record the login event for auditing and security monitoring.

### RAM vs. Disk Storage

- **RAM:** Temporary working memory. Its contents are generally lost when power is removed.
- **Disk/SSD:** Persistent storage. Data remains available after the computer is powered off, unless it is deleted or the storage is damaged.

**Security relevance:** Authentication logs, application records, and system files are important sources of evidence during security investigations.

## 4. Hardware vs. Software

| Hardware | Software |
|---|---|
| Physical components of a computer. | Programs and instructions executed by the computer. |
| CPU, RAM, motherboard, SSD, keyboard. | Windows, Linux, browsers, applications. |
| Can be physically inspected. | Can be installed, updated, configured, or executed. |

Both are necessary for a functioning computer.

**Security relevance:** Software vulnerabilities can allow attackers to access or manipulate hardware resources, such as memory, storage, and network interfaces.

## 5. General-Purpose Computers and Embedded Systems

### General-purpose computers

Designed to perform many different tasks by running different applications.

Examples:
- Desktop computers
- Laptops
- Smartphones
- Servers

### Embedded systems

Computing systems built into larger devices to perform specific functions.

Examples:
- Smart thermostats
- Network printers
- Routers
- Security cameras
- Door badge readers
- Automotive anti-lock braking systems (ABS)

### Internet of Things (IoT)

IoT refers to physical devices connected to a network that can exchange data or communicate with other systems.

Many IoT devices have security weaknesses because of:
- Default or weak passwords
- Outdated firmware
- Limited security features
- Poor network segmentation
- Unnecessary exposed services

**Defensive measures:**

1. Change default credentials.
2. Install vendor firmware updates.
3. Disable unnecessary services.
4. Place IoT devices on a separate VLAN.
5. Restrict communication between IoT devices and critical systems.

## 6. Input Validation and Application Security

Input validation checks whether submitted data meets the application's expected requirements.

For example, a login form may reject:
- Usernames exceeding the permitted length.
- Unsupported or forbidden characters.
- Unexpected input formats.

Poor input handling can contribute to vulnerabilities such as:

- **SQL Injection (SQLi):** Malicious input manipulates database queries.
- **Cross-Site Scripting (XSS):** Malicious script content is injected into a web application and executed in another user's browser.

Input validation is useful, but it is not a complete defence. Applications should also use:

- Parameterized SQL queries to prevent SQL injection.
- Context-aware output encoding to reduce XSS risk.
- Server-side validation rather than relying only on browser-side checks.
- Appropriate access controls and error handling.

**SOC perspective:** Repeated rejected requests from one source IP may indicate probing or automated testing. However, rejected requests alone do not prove a successful attack.

## 7. Practical Lab: Brightwater Clinic

### Scenario

Brightwater Clinic is a fictional medical practice. The IT lead, Dana, requested an initial review of its device inventory and patient portal logs.

The practice environment provided a simulated Linux terminal on `bw-srv-01`.

### Task 1: Read the handover notes

**Command:**

```bash
cat notes.txt
```

**Purpose:** Display the contents of a text file.

**Finding:** The IT lead requested a device inventory review, system hardware information, firmware information, and process inspection.

### Task 2: Inspect the device inventory

**Commands:**

```bash
cd inventory/
ls
cat devices.csv
```

**Purpose:**
- `cd inventory/` changes the current directory.
- `ls` lists directory contents.
- `cat devices.csv` displays the inventory file.

**Finding:** The inventory contained general-purpose computers and embedded devices across different network segments.

| Hostname | Device | Type | Network |
|---|---|---|---|
| bw-srv-01 | File and patient-portal server | General-purpose | Servers |
| bw-desk-02 | Reception desktop PC | General-purpose | Office |
| bw-lap-07 | Doctor laptop | General-purpose | Office |
| bw-rtr-01 | Router and firewall | Embedded | Servers |
| bw-prn-01 | Network printer | Embedded | IoT |
| bw-thermo-01 | Smart thermostat | Embedded | Office |
| bw-cam-03 | Security camera | Embedded | IoT |
| bw-badge-01 | Door badge reader | Embedded | IoT |

### Task 3: Count embedded devices

**Command:**

```bash
grep -c embedded devices.csv
```

**Purpose:**
- `grep` searches for matching text.
- `-c` counts matching lines instead of displaying them.
- `embedded` is the search term.
- `devices.csv` is the target file.

**Output:**

```text
5
```

**Finding:** The inventory contains five embedded devices.

### Task 4: Identify the embedded device on the office network

**Command:**

```bash
grep embedded devices.csv | grep office
```

**Purpose:**
- The first `grep` filters lines containing `embedded`.
- The pipe (`|`) passes the first command's output to the next command.
- The second `grep` filters those results for `office`.

**Output:**

```text
bw-thermo-01,smart thermostat,embedded,office
```

**Finding:** `bw-thermo-01`, the smart thermostat, is an embedded device connected to the office network.

**Security concern:** An IoT device on the office network may increase the attack surface. It should be reviewed and, where appropriate, moved to a dedicated IoT VLAN with restricted access to internal systems.

### Task 5: Inspect rejected application inputs

**Command:**

```bash
grep REJECTED /var/log/portal/app.log
```

**Purpose:** Search the patient portal application log for entries containing `REJECTED`.

**Output:**

```text
2026-11-06T09:14:37Z REJECTED src=203.0.113.77 form=login reason="username longer than 64 characters"

2026-11-06T09:14:52Z REJECTED src=203.0.113.77 form=login reason="username contains forbidden characters"

2026-11-06T09:15:03Z REJECTED src=203.0.113.77 form=search reason="query longer than 200 characters"
```

**Findings:**
- Three rejected input attempts were recorded.
- All three events originated from `203.0.113.77`.
- Two attempts targeted the login form.
- One attempt targeted the search form.
- The application rejected the inputs because they violated its validation rules.

**Security interpretation:** These events are consistent with input probing. Further investigation would be required to determine the source, intent, and whether any requests succeeded.

### Task 6: Record the findings

**Command:**

```bash
echo "Findings: bw-thermo-01 (embedded) on office network. Portal rejected 3 inputs from 203.0.113.77 on 09:14 UTC." >> ~/audit-notes.txt
```

**Purpose:**
- `echo` prints the supplied text.
- `>>` appends the text to a file.
- `~/audit-notes.txt` identifies the report file in the user's home directory.
- Unlike `>`, `>>` does not overwrite existing content.

**Finding:** The initial security observations were recorded in `audit-notes.txt`.

---

## 8. Final Lab Findings

| Investigation item | Result |
|---|---|
| Total devices listed | 8 |
| General-purpose computers | 3 |
| Embedded devices | 5 |
| Embedded device on office network | `bw-thermo-01` |
| Rejected portal requests | 3 |
| Source IP | `203.0.113.77` |
| Affected application forms | Login and search |
| Report file | `~/audit-notes.txt` |

### Recommended defensive actions

1. Review the network placement of `bw-thermo-01`.
2. Check its firmware version and update status.
3. Review the three rejected requests and search for related events.
4. Check whether the source IP generated successful requests or other suspicious activity.
5. Preserve relevant logs for further investigation.

**Important:** The lab did not establish that the source IP successfully compromised the portal. It demonstrated how to identify and document suspicious input activity.

## 9. Knowledge Check — Answer Key

1. **Four IPOS stages:** Input, Processing, Output, Storage.
2. **Saving a document to a hard drive:** Storage.
3. **A Wi-Fi-connected smart refrigerator:** An embedded IoT system.
4. **Why is Input critical to cybersecurity?** It is a common entry point for malicious data, including SQL injection attempts.
5. **Number of embedded devices:** 5.
6. **Embedded device on the office network:** `bw-thermo-01`.
7. **Source IP of rejected requests:** `203.0.113.77`.

## 10. Key Takeaways

- Computers accept, process, output, and store data.
- IPOS explains the basic information-processing cycle.
- Hardware and software work together.
- Embedded systems and IoT devices are part of an organization's attack surface.
- Input validation helps reject unexpected or malicious data.
- Linux commands such as `cat`, `ls`, `cd`, and `grep` are useful for basic system inspection and log analysis.
- SOC analysts must distinguish observed evidence from assumptions about attacker intent.

## 11. Practical Environment and Limitations

This lesson used a browser-based simulated Linux terminal.

The commands and findings documented here describe the fictional Brightwater Clinic environment. They should not be treated as observations from a real production network.

The simulation also saved its practice history privately; it did not provide verified assessment completion.

---

**Learning status:** Completed  
**Next topic:** Windows Fundamentals

**PHANTOM | SOC Analyst Learning Journey**  
*Learn. Practise. Investigate. Document.*
