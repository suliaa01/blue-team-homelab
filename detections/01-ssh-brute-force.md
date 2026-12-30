# Detection 01: SSH brute force

| | |
|---|---|
| **Goal** | Confirm that Wazuh catches repeated failed SSH logins |
| **MITRE ATT&CK** | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) |
| **Environment** | Wazuh 4.14 manager, agent on a Debian 13 DNS server |
| **Date** | December 30, 2026 |

## Test
From my own PC, I tried to SSH in as a user that doesn't exist and
entered several wrong passwords in a row. I ran the test twice.

## What fired

| Rule | Level | Description |
|------|-------|-------------|
| 5710 | 5  | Login attempt with a non-existent user |
| 5503 | 5  | Login failed |
| 2502 | 10 | Password missed more than once |
| 5712 | 10 | SSH brute force |

On the second run, the brute force alert (5712) fired at 14:36:34,
about 22 seconds after the first attempt.

![Wazuh alerts for the SSH brute force test](01-ssh-brute-force-alerts.png)

*Run 1 (14:33) stayed below the threshold, so 5712 didn't fire.
Run 2 (14:36) triggered 5712, outlined in red.*

**Query used in Threat Hunting:** `rule.id:(5710 or 5503 or 2502 or 5712)`

## Investigation
- Source IP matched my own PC.
- No login succeeded that shouldn't have.

**Verdict:** True positive, authorized test.

## Lesson learned
My first run, with 5 failed attempts, didn't trigger rule 5712.
It needs about 8 matching events within two minutes, so a slow,
spaced-out brute force could stay under the threshold.

## Next step
Write a custom rule for lower-and-slower attempts and document it
as Detection 02.
