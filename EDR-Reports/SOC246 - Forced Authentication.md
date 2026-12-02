# SOC246 - Forced Authentication

## Introduction

In this investigation, I analyzed the **"Forced Authentication" (SOC246)** alert from the Let's Defend platform.

I selected this alert to practice my SOC monitoring and investigation skills. Throughout the investigation, I followed the incident response workflow, analyzed the available evidence, evaluated the potential impact, and determined whether escalation to another tier was necessary.

## 1. Alert Overview

To begin the investigation, I accepted the alert and reviewed the information provided.

After carefully examining the initial details, I identified several important indicators, including the following source IP address:

- **Source IP:** `120.48.36.175`

<img width="1058" height="537" alt="Screenshot From 2026-12-02 14-17-04" src="https://github.com/user-attachments/assets/25f4a1ff-b62f-4196-9dd5-a2a27aee2986" />


*The initial alert information provided by the Let's Defend platform.*

Before proceeding with the investigation, I opened the ticket to access the associated playbook and follow the recommended investigation steps.

## 2. Threat Intelligence Analysis

<img width="806" height="409" alt="Screenshot From 2026-12-02 14-36-21" src="https://github.com/user-attachments/assets/225c121f-d0cd-4254-b48a-615956c76e64" />


To determine whether the traffic was potentially malicious, I submitted the source IP address to a threat intelligence platform.

In this case, I used **VirusTotal** to analyze the IP address and review its reputation.

The results indicated that the source IP address was associated with malicious activity, increasing the likelihood that the connection was part of an attack.

<img width="1363" height="619" alt="Screenshot From 2026-12-02 14-25-21" src="https://github.com/user-attachments/assets/ba35db45-8618-4743-b232-e833d6a0c876" />


*Threat intelligence results for the suspicious source IP address.*

## 3. Log Analysis

Before continuing with the playbook, I performed a quick review of the available logs to better understand what had occurred.

During this initial search, I identified **22 brute-force attempts** and found evidence indicating that the attacker had successfully authenticated to the server.

This discovery confirmed that the incident was not limited to unsuccessful login attempts. The attacker had gained access to the target system.

<img width="997" height="544" alt="Screenshot From 2026-12-02 14-29-22" src="https://github.com/user-attachments/assets/1360f0b3-1804-4a80-8fed-b92fbbd87134" />


*Log evidence showing repeated authentication attempts and successful access.*

## 4. Host Investigation

After reviewing the authentication logs, I investigated the affected host to identify additional suspicious activity.

During this process, I discovered potentially malicious commands and evidence suggesting that the attacker had attempted to conceal their activity.

Two commands were particularly relevant:

<img width="1164" height="113" alt="Screenshot From 2026-12-02 14-32-33" src="https://github.com/user-attachments/assets/b6834998-d903-4cdc-9878-577cea322037" />
*Evidence of suspicious commands executed during the incident.*

### `clear logging`

This command can be used on Cisco IOS devices to clear the logging buffer.

Its execution may indicate an attempt to remove evidence of previous activity. However, clearing the logging buffer does not necessarily erase all logs stored elsewhere, such as remote syslog servers.

### `no username cisco support`

This command appeared during the investigation and required further analysis.

The modification of local user accounts on network devices can be associated with unauthorized account changes, persistence, or attempts to alter existing access.

The observed command should be validated against the device configuration and surrounding logs to determine its exact effect.

The activity also raised concerns about a possible backdoor or unauthorized account remaining on the server.

Based on these findings, I determined that the incident required further investigation by the next SOC tier.

<img width="778" height="617" alt="Screenshot From 2026-12-02 15-20-57" src="https://github.com/user-attachments/assets/2ca69dc5-1204-4579-9e5c-2f0f350ba7f4" />

## 5. Playbook Analysis

After completing the initial investigation, I continued with the incident response playbook.

### Attack Classification

<img width="807" height="345" alt="Screenshot From 2026-12-02 14-36-38" src="https://github.com/user-attachments/assets/48498b15-c738-4061-9db4-f0620521dfd5" />


The activity was consistent with an **SSH brute-force attack**.

Since the playbook did not provide a specific option for this attack type, I selected:

- **Attack Type:** Other

### Authorization Check

<img width="803" height="511" alt="Screenshot From 2026-12-02 14-37-24" src="https://github.com/user-attachments/assets/784207a8-4433-4c3b-820b-3c8791e256f0" />

I reviewed the available email information to determine whether the activity could have been part of an authorized penetration test.

No evidence of an authorized security test was found.

Therefore, I concluded that the activity was likely unauthorized.

### Internal or External Attack

<img width="800" height="392" alt="Screenshot From 2026-12-02 14-37-50" src="https://github.com/user-attachments/assets/345865e9-3401-4020-94ed-cb0451766ee9" />

I compared the source and destination IP addresses:

| Field | IP Address |
|---|---|
| Source | `120.48.36.175` |
| Destination | `104.26.15.61` |

Based on the available information, I classified the activity as an **external attack**.

### Authentication Result

<img width="804" height="332" alt="Screenshot From 2026-12-02 14-39-09" src="https://github.com/user-attachments/assets/ec287a1c-42d4-4cf2-9ec2-1293fbafe352" />

The logs showed that the attacker successfully authenticated using the following credentials:

| Field | Value |
|---|---|
| Username | `Admin` |
| Password | `Password` |

The use of weak credentials contributed to the successful compromise of the server.

### Containment Status

<img width="810" height="564" alt="Screenshot From 2026-12-02 14-39-26" src="https://github.com/user-attachments/assets/ad71792a-d065-4bf2-b3b1-b82629c99ca5" />

According to the information available in the alert, the affected host had already been contained.

<img width="1061" height="351" alt="Screenshot From 2026-12-02 14-39-45" src="https://github.com/user-attachments/assets/acc07e94-42c1-4be8-b21c-7e79ee1f7bba" />

However, containment alone was not sufficient to consider the incident fully resolved.

## 6. Escalation

<img width="793" height="607" alt="Screenshot From 2026-12-02 14-42-00" src="https://github.com/user-attachments/assets/dbc425d6-8332-48cf-be6d-0e21c16352f9" />

The investigation revealed that the attacker had successfully accessed the server and may have attempted to establish or maintain unauthorized access.

In addition to the successful authentication, the suspicious commands raised concerns about possible persistence and evidence removal.

For these reasons, I escalated the incident to the next SOC tier for further investigation.

The following actions were recommended:

- Investigate the possibility of an unauthorized account or backdoor.
- Review the device configuration for suspicious changes.
- Examine additional logs to identify the full scope of the compromise.
- Verify whether the attacker accessed or modified sensitive information.
- Ensure that the compromised credentials are changed.
- Confirm that the host is properly secured before returning it to service.

## Conclusion

<img width="1056" height="484" alt="Screenshot From 2026-12-02 14-59-02" src="https://github.com/user-attachments/assets/bf1c63dd-4fc4-46a4-a0fb-b53aec5208d8" />
<img width="1058" height="380" alt="Screenshot From 2026-12-02 14-59-32" src="https://github.com/user-attachments/assets/c248b003-e931-47c5-8044-558fc6a70fd3" />
<img width="1057" height="377" alt="Screenshot From 2026-12-02 14-59-44" src="https://github.com/user-attachments/assets/c6d95662-dbc4-4497-b666-14c7be9d6370" />
<img width="1057" height="377" alt="Screenshot From 2026-12-02 14-59-59" src="https://github.com/user-attachments/assets/ba6a3b24-220c-4c13-99c6-8aa90b71e2aa" />
<img width="1057" height="377" alt="Screenshot From 2026-12-02 15-00-04" src="https://github.com/user-attachments/assets/3d2a5b04-fac0-4ce8-a121-85b7ccabc630" />

The investigation revealed a successful brute-force attack against the server, caused by weak authentication credentials.

The attacker gained access using a privileged account, which significantly increased the potential impact of the compromise.

After gaining access, the attacker executed suspicious commands that may have been intended to remove evidence or modify access to the system.

The possibility of a remaining backdoor or unauthorized account represents an additional security concern.

Although the host had already been contained, I escalated the incident to the next SOC tier for a more comprehensive investigation and remediation.

**Final Assessment:** Successful external brute-force attack with potential persistence.

**Difficulty:** Easy

## Lessons Learned

This investigation demonstrated how a relatively simple brute-force attack can lead to a successful system compromise when weak credentials are used.

It also highlighted the importance of reviewing authentication logs, correlating events, using threat intelligence, and identifying suspicious activity after an attacker gains access.

Organizations should enforce strong password policies, implement multi-factor authentication where possible, restrict remote access, and monitor authentication attempts for suspicious patterns.

Security awareness is also essential. Employees and administrators must understand the risks associated with weak passwords and the importance of following secure authentication practices.

This case reinforced the importance of not only detecting an attack, but also investigating its impact and escalating the incident when further analysis is required.
