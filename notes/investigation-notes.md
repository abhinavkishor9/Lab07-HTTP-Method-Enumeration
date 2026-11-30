
# Investigation Notes – Lab 07: HTTP Method Enumeration

## 1. Investigation Summary

This investigation attempted to identify HTTP methods advertised by the web server running on a Metasploitable 2 virtual machine.

The Metasploit auxiliary module `auxiliary/scanner/http/options` was selected to send an HTTP OPTIONS request to the target.

The target was reachable, Metasploit started successfully, and PostgreSQL connectivity was confirmed.

The scanner completed its execution against one target. However, no HTTP response code, Allow header, or method list appeared in the supplied output.

The method-enumeration result was therefore classified as inconclusive.

## 2. Target Information

| Attribute | Observed Value |
|---|---|
| Target system | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Network interface | eth0 |
| IPv4 address | 192.168.174.129 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.174.255 |
| Attacker environment | Ubuntu WSL |

The target IP address was verified from the Metasploitable console using:

`ifconfig`

The `eth0` interface was UP and reported the IPv4 address `192.168.174.129`.

## 3. Network Connectivity Validation

From Ubuntu WSL, the following command was executed:

`ping -c 4 192.168.174.129`

### Result

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum RTT | 0.568 ms |
| Average RTT | 0.660 ms |
| Maximum RTT | 0.766 ms |

### Observation

All four ICMP echo requests received responses from the target.

This confirmed network-level reachability between Ubuntu WSL and Metasploitable 2 at the time of testing.

## 4. Metasploit Environment Validation

Metasploit was launched using:

`msfconsole`

The console displayed:

- Metasploit version: `6.5.12-dev-`
- Existing database found during startup.
- Ruby gem warnings involving `base64` and `logger`.

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Observation

Metasploit started successfully and PostgreSQL connectivity was confirmed.

The Ruby gem warnings did not prevent the console from launching or the HTTP scanner from executing.

## 5. Module Selection

The following module was selected:

`use auxiliary/scanner/http/options`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | HTTP Options Detection |
| Module path | auxiliary/scanner/http/options |
| Module category | Auxiliary scanner |
| Purpose | Display available HTTP options for each system |
| Module rank | Normal |
| Check supported | No |

The module description identifies its purpose as discovering HTTP options supported by the target web server.

## 6. Module Configuration

The available options were reviewed using:

`show options`

The target was configured using:

`set RHOSTS 192.168.174.129`

The following options were explicitly configured:

| Option | Configured value | Purpose |
|---|---|---|
| RHOSTS | 192.168.174.129 | Target IP address |
| RPORT | 80 | HTTP service port |
| SSL | false | SSL/TLS disabled |
| TARGETURI | / | Root resource |
| THREADS | 1 | Scanning concurrency |

Additional options observed:

| Option | Value |
|---|---|
| Proxies | Not configured |
| VHOST | Not configured |

The final configuration was reviewed using:

`show options`

All displayed values matched the intended target configuration.

## 7. Scanner Execution

The module was executed using:

`run`

### Actual Output

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Observation

The module reported that one of one hosts had been processed.

However, the supplied output did not display:

- An HTTP response code.
- An Allow response header.
- An HTTP method list.
- Any additional method-identification details.

## 8. Findings

### Finding 1 – Target Connectivity

**Status:** Confirmed

The target responded to all four ICMP echo requests.

Packet loss was 0%.

This confirms basic network reachability during the investigation.

### Finding 2 – Metasploit Database Connection

**Status:** Confirmed

The `db_status` command returned:

`Connected to msf. Connection type: postgresql.`

The database connection was active during the session.

### Finding 3 – Module Configuration

**Status:** Confirmed

The module was configured with:

- RHOSTS: `192.168.174.129`
- RPORT: `80`
- SSL: `false`
- TARGETURI: `/`
- THREADS: `1`

The final options were reviewed before execution.

### Finding 4 – Scanner Execution

**Status:** Confirmed

The scanner reported:

`Scanned 1 of 1 hosts (100% complete)`

This confirms that the module completed its execution cycle against the configured target.

It does not independently confirm that the server returned usable HTTP method information.

### Finding 5 – HTTP Method Information

**Status:** Not established

The supplied scanner output did not contain an HTTP response code, Allow header, or supported method list.

No specific HTTP methods can therefore be recorded as confirmed findings.

### Finding 6 – HTTP Response Details

**Status:** Not established

The available output does not establish:

- Whether the target returned HTTP 200, 204, or another response code.
- Whether an Allow header was returned.
- Whether the response was empty.
- Why the module did not display method information.

These details would require further validation.

## 9. Evidence-Based Assessment

| Observation | Interpretation |
|---|---|
| Four successful ping replies | Target was reachable |
| PostgreSQL connected | Metasploit database was available |
| RHOSTS configured | Correct target was specified |
| RPORT set to 80 | HTTP service port configured |
| SSL false | Plain HTTP connection selected |
| TARGETURI set to / | Root resource selected |
| Scanner processed 1 of 1 hosts | Execution cycle completed |
| No method list displayed | Supported methods were not established |

### Potential Security Considerations

- HTTP methods advertised by a web server may reveal information about its configuration.
- Unnecessary methods may increase the exposed attack surface.
- PUT and DELETE methods may warrant additional review if advertised.
- WebDAV-related methods may require configuration assessment.

These are general assessment considerations, not findings confirmed against this target.

### What Was Not Established

The investigation did not establish:

- Which HTTP methods the target advertises.
- Whether GET or POST is supported.
- Whether PUT or DELETE is enabled.
- Whether TRACE is enabled.
- Whether WebDAV methods are exposed.
- Whether any state-changing HTTP operation is permitted.
- Whether the web server is vulnerable to a specific attack.

## 10. Investigation Conclusion

The Metasploit HTTP Options Detection module was successfully selected, configured, and executed against the Metasploitable 2 target at `192.168.174.129:80`.

The target was reachable, and the Metasploit database connection was active.

The module reported that one of one hosts had been processed. However, the supplied output did not include an HTTP response code, an Allow header, or a list of supported HTTP methods.

The investigation therefore concludes that the scanner execution completed but the HTTP method-enumeration result remains inconclusive.

Further validation would be necessary to determine which methods the target advertises.

## 11. Lessons Learned

- Verify target connectivity before HTTP enumeration.
- Review module information and options before execution.
- Understand the purpose of the HTTP OPTIONS method.
- Distinguish scanner completion from successful information retrieval.
- Do not invent an HTTP method list when none is returned.
- Record missing response details as an investigation limitation.
- Avoid assuming that an advertised method can successfully perform an operation.
- Maintain a clear distinction between enumeration and exploitation.
