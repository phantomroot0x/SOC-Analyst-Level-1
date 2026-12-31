# Linux Commands — Lesson 01

**Lesson:** What Is a Computer?  
**Environment:** Simulated Linux Terminal  
**Hostname:** `bw-srv-01`

## 1. `ls`

**Purpose:** Lists files and directories in the current location.

```bash
ls
```

**Observed output:**

```text
hw  inventory  notes.txt  tickets
```

## 2. `cat`

**Purpose:** Displays the contents of a file.

```bash
cat notes.txt
cat devices.csv
```

**Use case:** Reading handover notes and inspecting device inventory records.

## 3. `cd`

**Purpose:** Changes the current working directory.

```bash
cd inventory/
```

**Use case:** Navigating to the directory containing the device inventory.

## 4. `grep`

**Purpose:** Searches text for matching patterns.

```bash
grep -c embedded devices.csv
```

**Flag:**
- `-c`: Counts matching lines instead of displaying them.

**Observed output:**

```text
5
```

## 5. Pipe (`|`)

**Purpose:** Passes the standard output of one command as standard input to another command.

```bash
grep embedded devices.csv | grep office
```

**Execution flow:**

1. First `grep` selects embedded-device records.
2. Pipe passes those records to the next command.
3. Second `grep` selects records containing `office`.

## 6. Searching Application Logs

**Command:**

```bash
grep REJECTED /var/log/portal/app.log
```

**Purpose:** Displays log entries containing the word `REJECTED`.

**SOC use case:** Filtering application logs to identify rejected requests and input-validation events.

## 7. `echo`

**Purpose:** Prints text to standard output.

```bash
echo "Investigation finding"
```

## 8. Output Redirection (`>>`)

**Purpose:** Appends command output to a file.

```bash
echo "Investigation finding" >> ~/audit-notes.txt
```

**Important distinction:**

| Operator | Behaviour |
|---|---|
| `>` | Creates or overwrites a file |
| `>>` | Creates or appends to a file |

## Command Summary

| Command / Operator | Main purpose |
|---|---|
| `ls` | List files and directories |
| `cat` | Display file contents |
| `cd` | Change directory |
| `grep` | Search matching text |
| `grep -c` | Count matching lines |
| `|` | Connect commands through a pipe |
| `echo` | Print text |
| `>>` | Append output to a file |

**Key takeaway:** These commands are useful for basic Linux navigation, file inspection, filtering, and introductory log analysis.

## Related Documentation

- [Lesson Theory — What Is a Computer?](../README.md)
- [Lab Overview and Practical Walkthrough](README.md)
- [Investigation Findings and Security Analysis](findings.md)

## Author

**Muhammad Zubair — PHANTOM**

- GitHub: [phantomroot0x](https://github.com/phantomroot0x)
- LinkedIn: [Muhammad Zubair](https://www.linkedin.com/in/muhammad-zubair-a30395309/)
