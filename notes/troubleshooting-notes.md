
# Troubleshooting Notes – Lab 07: HTTP Method Enumeration

## 1. Overview

This document records the environment checks, startup warnings, database connection status, module configuration, and scanner output encountered during HTTP method enumeration against Metasploitable 2.

The lab was performed using Ubuntu WSL, VMware Workstation, Metasploitable 2, and Metasploit Framework.

## 2. Target Network Verification

### Observation

The Metasploitable 2 network configuration was checked using:

`ifconfig`

The `eth0` interface reported:

- IPv4 address: `192.168.174.129`
- Broadcast address: `192.168.174.255`
- Subnet mask: `255.255.255.0`
- Interface state: UP

### Validation

From Ubuntu WSL:

`ping -c 4 192.168.174.129`

### Result

- Four packets transmitted.
- Four packets received.
- Zero percent packet loss.
- Average response time: 0.660 ms.

### Conclusion

Network connectivity was working. No network troubleshooting or VMware adapter changes were required during this exercise.

## 3. Metasploit Startup Warnings

### Observation

When `msfconsole` was launched, Ruby displayed warnings involving unresolved or ambiguous gem specifications.

The affected gems were:

- `base64`
- `logger`

Multiple installed versions were listed.

### Result

Despite the warnings:

- Metasploit started successfully.
- The console displayed version `6.5.12-dev-`.
- The existing database was found during startup.
- PostgreSQL connectivity was confirmed.
- The HTTP OPTIONS module loaded.
- The scanner executed successfully.

### Conclusion

The Ruby warnings were non-blocking during this exercise.

No gem cleanup, package modification, or Ruby environment changes were required.

**Troubleshooting lesson:** Do not modify installed gems merely because a warning appears. First determine whether it causes an actual operational problem.

## 4. Database Connectivity

### Observation

During Metasploit startup, the following message appeared:

`Running the 'init' command for the database: Existing database found, attempting to start it`

### Validation

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Conclusion

PostgreSQL was connected to Metasploit during this session.

Database connectivity was not a blocking issue during the HTTP OPTIONS scan.

## 5. HTTP Module Selection

### Observation

The following module was selected:

`auxiliary/scanner/http/options`

Module information was reviewed using:

`info`

The description stated:

`Display available HTTP options for each system`

### Result

The module loaded successfully.

The available options were displayed using:

`show options`

### Conclusion

No module loading failure occurred.

## 6. Module Configuration

### Observation

The initial options showed:

- RHOSTS was empty.
- RPORT was 80.
- SSL was false.
- TARGETURI was `/`.
- THREADS was 1.
- VHOST was empty.
- Proxies were not configured.

### Actions

The target was configured:

`set RHOSTS 192.168.174.129`

The HTTP service port was configured:

`set RPORT 80`

SSL was kept disabled:

`set SSL false`

The thread count was set to one:

`set THREADS 1`

The configuration was reviewed using:

`show options`

### Result

| Option | Final value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 80 |
| SSL | false |
| TARGETURI | / |
| THREADS | 1 |
| VHOST | Not configured |
| Proxies | Not configured |

### Conclusion

The module configuration matched the intended HTTP target and root resource.

## 7. Scanner Execution

### Observation

The module was executed using:

`run`

### Result

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Interpretation

The module completed its execution cycle against one target.

However, no HTTP response code, Allow header, or supported HTTP methods were displayed.

### Conclusion

The scanner execution completed, but the supplied output did not establish which HTTP methods the server advertises.

## 8. Missing HTTP Method Details

### Observation

The scanner output did not include:

- HTTP status code.
- Allow header.
- Supported HTTP methods.
- Additional HTTP response information.

### Interpretation

The missing output does not establish that the server supports no HTTP methods.

It also does not establish that OPTIONS is disabled or that the target is unavailable.

The exact reason for the lack of displayed method details remains unknown.

### Possible Follow-Up Checks

The following checks were not performed during this lab but could help investigate the missing response details:

- Send a direct HTTP OPTIONS request to the root resource.
- Inspect the returned HTTP status code and headers.
- Check whether the web server returns an Allow header.
- Compare the direct response with the Metasploit module output.
- Review whether the target URI or virtual-host configuration affects the response.

These are follow-up investigation ideas, not confirmed explanations for the observed output.

## 9. Issues That Did Not Occur

The following problems were not encountered:

- Target connectivity failure.
- Metasploit console startup failure.
- PostgreSQL connection failure.
- HTTP module loading failure.
- Missing target IP configuration.
- Scanner process termination.

The main investigation limitation was the absence of detailed HTTP method information in the supplied scanner output.

## 10. Final Status

| Component | Status |
|---|---|
| Metasploitable VM | Running |
| Target IP verification | Successful |
| WSL-to-target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| HTTP module selection | Successful |
| Target configuration | Successful |
| Scanner execution | Completed |
| HTTP method identification | Inconclusive |
| Response code captured | No |
| Allow header captured | No |

## 11. Key Takeaway

The HTTP OPTIONS module completed its execution, but the supplied result did not contain the information needed to identify supported HTTP methods.

A scanner progress message is not equivalent to successful method enumeration.

Further validation should focus on obtaining and reviewing the actual HTTP response rather than assuming that the target returned no supported methods.
