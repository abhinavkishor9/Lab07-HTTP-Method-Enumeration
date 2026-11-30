# Lab 07 – HTTP Method Enumeration
## Overview

This lab focuses on identifying HTTP methods advertised by a web server using the Metasploit Framework.

The HTTP OPTIONS method allows a client to request information about the communication options supported by a server or a particular resource.

The Metasploit auxiliary module `auxiliary/scanner/http/options` was selected to examine the HTTP service exposed by the Metasploitable 2 target.

The module was configured for TCP port 80 and the root resource `/`.

The scanner completed its execution against one target. However, the supplied output did not display an HTTP response code, an Allow header, or any HTTP methods.

The result was therefore recorded as an inconclusive method-enumeration attempt rather than as a successful identification of supported methods.

## Lab Environment

| Component | Details |
|---|---|
| Attacker environment | Ubuntu 24.04 under WSL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Target network interface | eth0 |
| Framework | Metasploit Framework |
| Metasploit version | 6.5.12-dev- |
| Database | PostgreSQL connected |
| Auxiliary module | auxiliary/scanner/http/options |
| Target service | HTTP |
| Target port | TCP 80 |
| Target URI | / |

## Objectives

- Understand HTTP methods and their purpose.
- Understand the HTTP OPTIONS method.
- Examine how a server advertises supported methods.
- Use Metasploit's HTTP Options Detection module.
- Configure and execute an HTTP OPTIONS scan.
- Interpret the scanner output and its limitations.
- Distinguish scan completion from successful method identification.
- Document findings without assuming that unreported methods are unsupported.

## Activities Performed

1. Started the Metasploitable 2 virtual machine in VMware.
2. Verified the target IP address using `ifconfig`.
3. Tested connectivity from Ubuntu WSL using `ping`.
4. Launched Metasploit Framework.
5. Verified PostgreSQL connectivity using `db_status`.
6. Selected `auxiliary/scanner/http/options`.
7. Reviewed module information using `info`.
8. Examined available options using `show options`.
9. Configured the target IP using `RHOSTS`.
10. Configured the HTTP port using `RPORT`.
11. Kept SSL disabled.
12. Configured the root resource using the default TARGETURI value.
13. Set the scanning thread count to 1.
14. Verified the final configuration.
15. Executed the HTTP OPTIONS scanner.
16. Reviewed and documented the returned output.

## Module Configuration

| Option | Configured value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 80 |
| SSL | false |
| TARGETURI | / |
| THREADS | 1 |
| VHOST | Not configured |
| Proxies | Not configured |

## Execution Result

The scanner was executed using:

`run`

The actual output was:

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

No HTTP response code, Allow header, or list of supported HTTP methods appeared in the supplied output.

## Key Findings

| Finding | Result |
|---|---|
| Target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| Module selection | Successful |
| Target configuration | Successful |
| Scanner execution | Completed |
| Hosts processed | 1 of 1 |
| HTTP response code displayed | No |
| Allow header displayed | No |
| HTTP methods identified | None returned in the supplied output |

## Analysis

The module was successfully selected, configured, and executed against the target.

However, execution completion does not establish that method enumeration succeeded.

The supplied output does not contain the HTTP response information needed to identify which methods the server advertises.

It would therefore be incorrect to claim that the target allows GET, POST, OPTIONS, PUT, DELETE, TRACE, or any other particular method based on this scan output.

The result does not establish whether the server supports or rejects any specific HTTP method.

## Scope and Limitations

This lab was restricted to HTTP OPTIONS scanning.

The following activities were not performed:

- HTTP authentication attacks.
- File uploads.
- File deletion.
- PUT or DELETE operation testing.
- WebDAV exploitation.
- SQL injection testing.
- Directory brute-forcing.
- Payload execution.
- Session creation.
- Post-exploitation.

The scan result is limited to the output returned by the Metasploit module during this exercise.

## Conclusion

The Metasploit HTTP Options Detection module was successfully loaded, configured, and executed against the Metasploitable 2 target on TCP port 80.

The scanner reported that one of one hosts had been processed, but it did not display an HTTP response code, an Allow header, or any HTTP methods.

Therefore, the exercise is recorded as an inconclusive HTTP method-enumeration attempt.

Further validation would be necessary to establish which HTTP methods are advertised by the target.

## Tools Used

- Metasploit Framework
- Ubuntu 24.04 under WSL
- Metasploitable 2
- VMware Workstation
- PostgreSQL database

## Key Learning

An HTTP scanner completing its execution does not automatically mean that useful HTTP method information was obtained. Analysts must examine the actual HTTP response and record only the methods and headers supported by the available evidence.
