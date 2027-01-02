# Case 01: SSH password guessing against a DNS server

*Lab exercise. I generated this activity myself, on my own home network, to test a detection. The timestamps, counts, and log lines are real. Addresses, hostnames, the client port, and the administrator account name are replaced with labels.*

| | |
|---|---|
| Date | January 1, 2027, 16:25 to 18:54 CST |
| Target | `DNS-SRV`, a Debian 13 server running Pi-hole and Unbound |
| Source | `VPN-ROUTER`, a travel router connected over WireGuard |
| Detection | Wazuh 5.0 monitor, "Repeated authentication failures", severity 2 (High) |
| Verdict | Benign true positive |
| Impact | None. No password guess succeeded |
| Analyst | Ahmed Sulieman |

## Key takeaways

- One source made 12 SSH connections to the DNS server in about two hours and failed to log in on every one of them.
- Wazuh rated every failure Low. The monitor that counts failures raised one High alert for each of the two bursts that followed its creation.
- I found one successful login from the same source, 24 minutes after the last burst. It was mine, made to prove that the search for successful logins worked.
- The first alert disappeared once it cleared, because alert history was turned off. I turned it on and repeated the test, and the second alert stayed on record.
- The monitor still misses slow guessing. By my calculation, a patient attacker could try about 860 passwords a day without an alert.

## Case summary

At 16:25 CST on January 1, `VPN-ROUTER` opened an SSH connection to `DNS-SRV` and failed to log in as `fakeuser`, an account that does not exist on the server. Four more connections followed by 17:58. Three of them tried `fakeuser` again, and one tried the real administrator account. Wazuh recorded each failure as a Low finding and raised no alert, because Wazuh 5.0 [ships no rules that count events](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html).

I had a monitor running by 18:05. It alerts when one source causes 8 or more failed-login findings on one host within 5 minutes. At 18:07 the source made three quick connections as `fakeuser`, which produced 9 findings. The alert started at 18:09.

At 18:25 the source failed three passwords in one connection to the administrator account. That produced 5 findings and no alert, which is the result I wanted for someone mistyping their own password. A second burst at 18:30 matched the first, with three connections and 9 findings, and the alert started at 18:31.

I then checked whether any guess had worked. None had, and I closed the case as a benign true positive: the monitor correctly detected password guessing, and the guessing was an authorized test.

## Credential access

The Wazuh export for the period holds 54 findings from this source: 42 failed logins and 12 closed connections.

| Time (CST) | Account | Connections | Failed-login findings | Alert |
|---|---|---|---|---|
| 16:25 | `fakeuser` | 1 | 5 | No monitor yet |
| 16:53 | `fakeuser` | 1 | 3 | No monitor yet |
| 17:06 | Administrator | 1 | 5 | No monitor yet |
| 17:56 | `fakeuser` | 1 | 3 | No monitor yet |
| 17:57 | `fakeuser` | 1 | 3 | No monitor yet |
| 18:07 | `fakeuser` | 3 | 9 | **18:09** |
| 18:25 | Administrator | 1 | 5 | None, below threshold |
| 18:30 | `fakeuser` | 3 | 9 | **18:31** |

![Failed-login findings in a rolling 5-minute window, with the alert threshold at 8](images/case-01-rolling-count.png)

### Findings are not guesses

Nine findings in the 18:30 burst came from three password guesses. SSH and PAM both log the same failure, so each connection produces more findings than guesses:

| Connection | Passwords tried | Failed-login findings |
|---|---|---|
| Nonexistent account | 1 | 3 |
| Nonexistent account | 3 | 5 |
| Real account | 3 | 5 |

I measured this before choosing the threshold. At 8, one mistyped session stays quiet, and a third single-guess connection sets off the alert.

### The finding with no username

In each `fakeuser` connection, one finding had an empty username. I compared the raw logs for the 16:25 connection (times in UTC):

```
Jan 01 22:25:37 DNS-SRV sshd-session[35721]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=VPN-ROUTER
Jan 01 22:25:51 DNS-SRV sshd-session[35721]: Connection reset by invalid user fakeuser VPN-ROUTER port REMOVED [preauth]
```

Both lines carry process ID 35721 on the same host, 14 seconds apart, so they belong to one SSH session. The PAM line leaves the username out, and the second line supplies it. Searching only for `user.name: "fakeuser"` would have missed a third of the failed logins in the 18:30 burst.

## Did any guess succeed?

After the 18:30 burst I searched for successful activity from the source and got no results. An empty result can also mean that the search is wrong or that the event is never recorded, so I tested it. I logged in with the correct administrator password and ran the same search again:

```
source.ip: "VPN-ROUTER" and event.outcome: "success"
```

It returned one finding, my own login at 18:54:55, rated Informational. The search works, so the earlier empty result is good evidence that no guess succeeded.

The logs show failed attempts on the administrator account and then a successful login from the same address. In a real case that pattern would stay open until the account owner confirmed the login. Here I am the owner, and I made it on purpose.

## Detection review

### What worked

The monitor turned 9 Low findings into one High alert both times and stayed quiet for the mistyped password. Each alert started within about two and a half minutes of the last failure in its burst.

![Severity counts for the 18:30 burst: 9 Low findings and none at any higher level](images/case-01-finding-levels.png)

### Cleared alerts left no record

By 18:16 the first alert had cleared and was gone from the Alerts page. The indexer settings showed why: `alert_history_enabled` was `false`, and it was listed as a default. An attack at 3 AM could have raised an alert and cleared it before anyone looked.

I turned history on:

```
PUT _cluster/settings
{
  "persistent": {
    "plugins.alerting.alert_history_enabled": true
  }
}
```

The 18:31 alert cleared at 18:36 and stayed on the page as Completed.

![Alert history showing the 18:31 alert as Completed at 18:36](images/case-01-alert-history.png)

### What the monitor still misses

- Slow guessing. Three guesses in one connection make 5 findings. Repeated just over every 5 minutes, that is about 860 guesses a day with no alert. This is a calculation from the measured counts, and I have not run it as a test.
- Guessing from many addresses. The monitor counts each source separately.
- An unattended alert. The monitor sends no notification yet, so someone has to open the page.

An earlier test had the same weakness. On December 30 I ran this activity against Wazuh 4.14, whose built-in rule 5712 needs 8 matching events in 120 seconds. The first run produced 5 and never triggered it. The second triggered it 22 seconds after the first event. That test is written up as [Detection 01](../detections/01-ssh-brute-force.md).

## Timeline

All times are CST on January 1, 2027. Finding times can run up to about 10 seconds behind the server's own log.

| Time | Event |
|---|---|
| 16:25 | First failed login as `fakeuser` |
| 16:53 | Second connection as `fakeuser` |
| 17:06 | Three failed passwords for the administrator account |
| 17:56 to 17:58 | Two more connections as `fakeuser` |
| 18:05 | Monitor created |
| 18:06 | Alert severity changed from 1 to 2 |
| 18:07 | First burst, 9 failed-login findings in 10 seconds |
| 18:09 | First alert |
| 18:16 | First alert cleared, no record kept |
| 18:24 | Alert history turned on |
| 18:25 | Three failed passwords for the administrator account, no alert |
| 18:30 | Second burst, 9 failed-login findings in 10 seconds |
| 18:31 | Second alert |
| 18:36 | Second alert cleared and kept as Completed |
| 18:54 | Successful administrator login, made by me to test the search |

## Recommendations

| Action | Reason | Status |
|---|---|---|
| Keep alert history on | Cleared alerts stay available for review | Done |
| Send a notification for each alert | The alert reaches someone without the page open | Planned |
| Alert on repeated failures followed by a successful login from the same source | This is the point where guessing may have become access | Planned |
| Add a second monitor with a longer window | Covers the slow guessing described above | Planned |
| Use SSH keys, one per device, and turn off password login | Password guessing stops working, and the key in the log shows which device connected | Recommended |

The last item also fixes an attribution limit in this case. Every device behind `VPN-ROUTER` appears as one address, so the logs show where the connections came from but cannot show which device made them.

## Detections

Monitor type: per bucket. Index: `wazuh-findings-v5-*`. Schedule: every minute. The query follows [Wazuh's brute-force guide](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html).

```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term": { "event.action": "authentication-failure" } },
        { "range": { "@timestamp": {
            "gte": "{{period_end}}||-5m",
            "lte": "{{period_end}}",
            "format": "epoch_millis" } } }
      ]
    }
  },
  "aggregations": {
    "by_source": {
      "composite": {
        "sources": [
          { "agent": { "terms": { "field": "wazuh.agent.name" } } },
          { "source_ip": { "terms": { "field": "source.ip" } } }
        ]
      }
    }
  }
}
```

Trigger condition, severity 2:

```json
{
  "buckets_path": { "failures": "_count" },
  "parent_bucket_path": "by_source",
  "script": { "source": "params.failures >= 8", "lang": "painless" }
}
```

Searches used in the investigation:

```
event.action: "authentication-failure"
source.ip: "VPN-ROUTER" and event.outcome: "success"
```

`event.outcome: "success"` also matches service and file events. For logins alone, use `event.action: "logged-in"`.

## Indicators

| Type | Value | Note |
|---|---|---|
| Source | `VPN-ROUTER` | Authorized test source, address removed |
| Account | `fakeuser` | Does not exist on the server |
| Process | `sshd-session` | Writes the failed-login lines |

These describe the test. None of them belongs on a blocklist.

## MITRE ATT&CK

| Tactic | Technique | Evidence |
|---|---|---|
| Credential Access | [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | 42 failed-login findings across 12 connections |

Wazuh also applied the Network Service Discovery technique in the 16:25 session, from its closed connection. I left that out because the connection was the end of a failed login, and nothing in the findings points to scanning.
