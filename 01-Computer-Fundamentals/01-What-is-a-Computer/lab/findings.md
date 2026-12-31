# Investigation Findings — Lesson 01

**Scenario:** Brightwater Clinic (Fictional)  
**Hostname:** `bw-srv-01`  
**Investigator:** PHANTOM  
**Evidence source:** Device inventory and patient portal application log  
**Environment:** Simulated Linux terminal

## 1. Device Inventory Findings

The device inventory contained eight records.

| Category | Count |
|---|---:|
| General-purpose computers | 3 |
| Embedded devices | 5 |
| Total devices | 8 |

## 2. Network Segmentation Finding

**Finding:** An embedded device was connected to the office network.

| Attribute | Value |
|---|---|
| Hostname | `bw-thermo-01` |
| Device | Smart thermostat |
| Classification | Embedded |
| Network | Office |

**Evidence:**

```text
bw-thermo-01,smart thermostat,embedded,office
```

**Security impact:** An inadequately secured IoT device on the office network could provide an additional attack path into internal systems.

**Recommendation:** Review its network access and consider moving it to a dedicated IoT VLAN with restrictive firewall rules.

## 3. Patient Portal Log Findings

**Finding:** Three application input attempts were rejected.

| Attribute | Observation |
|---|---|
| Source IP | `203.0.113.77` |
| Total rejected events | 3 |
| First event | 09:14:37 UTC |
| Last event | 09:15:03 UTC |
| Affected forms | Login and search |

**Observed rejection reasons:**

1. Username exceeded 64 characters.
2. Username contained forbidden characters.
3. Search query exceeded 200 characters.

**Security interpretation:** The events indicate repeated attempts to submit inputs that violated application validation rules. This may represent input probing, but the available evidence does not establish malicious intent or successful exploitation.

**Recommended follow-up:**

- Search for other requests from the same source IP.
- Determine whether any requests were accepted.
- Review authentication failures and successful login events around the same timestamps.
- Check whether the application generated additional security alerts.

## 4. Recorded Audit Note

The following command was used to append the initial findings:

```bash
echo "Findings: bw-thermo-01 (embedded) on office network. Portal rejected 3 inputs from 203.0.113.77 on 09:14 UTC." >> ~/audit-notes.txt
```

## 5. Final Assessment

| Finding | Assessment |
|---|---|
| Embedded devices present | Confirmed |
| Embedded device on office network | Confirmed |
| Rejected application inputs | Confirmed |
| Successful exploitation | Not established |
| Malicious attribution | Not established |

## 6. Conclusion

The exercise demonstrated how device inventory analysis and basic application log filtering can reveal security-relevant observations.

The primary findings were an embedded thermostat on the office network and three rejected patient portal input attempts from the same source IP.

Further investigation would be necessary before declaring a security incident.

---

**Finding status:** Documented  
**Investigation scope:** Introductory inventory and log review  
**PHANTOM | SOC Analyst Learning Journey**

## Related Documentation

- [Lesson Theory — What Is a Computer?](../README.md)
- [Lab Overview and Practical Walkthrough](README.md)
- [Linux Commands Reference](commands.md)

## Author

**Muhammad Zubair — PHANTOM**

- GitHub: [phantomroot0x](https://github.com/phantomroot0x)
- LinkedIn: [Muhammad Zubair](https://www.linkedin.com/in/muhammad-zubair-a30395309/)
