
# Timeline – Lab 07: HTTP Method Enumeration

## Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Started Metasploitable 2 in VMware | Target VM running |
| 2 | Executed `ifconfig` on Metasploitable | Confirmed target IP `192.168.174.129` |
| 3 | Executed `ping -c 4 192.168.174.129` from Ubuntu WSL | Four responses received; 0% packet loss |
| 4 | Launched `msfconsole` | Metasploit console started |
| 5 | Checked database using `db_status` | PostgreSQL connection confirmed |
| 6 | Selected `auxiliary/scanner/http/options` | HTTP Options Detection module loaded |
| 7 | Reviewed module information using `info` | HTTP OPTIONS detection purpose examined |
| 8 | Reviewed module settings using `show options` | Available configuration examined |
| 9 | Configured `RHOSTS` | Target set to `192.168.174.129` |
| 10 | Configured `RPORT` | HTTP port set to 80 |
| 11 | Configured `SSL` | SSL disabled |
| 12 | Configured `THREADS` | Thread count set to 1 |
| 13 | Reviewed final options | Target and request configuration verified |
| 14 | Executed `run` | HTTP OPTIONS scan completed |
| 15 | Reviewed scanner output | One of one hosts reported as scanned |
| 16 | Evaluated available evidence | No response code, Allow header, or method list displayed |
| 17 | Documented investigation limitations | Method enumeration result recorded as inconclusive |

## Key Observations

- The target was reachable from Ubuntu WSL.
- Metasploit started despite Ruby gem warnings.
- PostgreSQL database connectivity was confirmed.
- The HTTP Options Detection module loaded successfully.
- The scanner was configured for TCP port 80.
- The target URI was `/`.
- SSL was disabled.
- The thread count was set to one.
- The scanner completed against one target.
- No HTTP response code was displayed.
- No Allow header was displayed.
- No supported HTTP methods were returned in the supplied output.

## Final Status

**Lab status:** Execution completed; enumeration inconclusive

**Assessment type:** HTTP method enumeration

**Module:** auxiliary/scanner/http/options

**Target:** 192.168.174.129

**Target port:** TCP 80

**Target URI:** /

**SSL:** false

**Hosts processed:** 1 of 1

**HTTP methods identified:** None returned in the supplied output

**Exploitation performed:** No

**Post-exploitation performed:** No

**Conclusion:** The HTTP OPTIONS scanner completed its execution cycle, but the available output did not establish which methods the target advertises. Further response-level validation is required.
