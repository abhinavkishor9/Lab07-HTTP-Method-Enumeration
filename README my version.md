# Lab07-HTTP-Method-Enumeration
## Overview
### 1. Introduction to HTTP

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

When a browser accesses a website, it sends HTTP requests to a server. The server processes those requests and returns HTTP responses.

Commonly used ports include:

| Port | Protocol |
|---|---|
| TCP 80 | HTTP |
| TCP 443 | HTTPS |

### 2. What Are HTTP Methods?

HTTP methods define the requested operation a client wants to perform on a resource.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieves a resource |
| HEAD | Retrieves response headers without the response body |
| POST | Submits information for server-side processing |
| OPTIONS | Requests information about supported communication options |
| PUT | Creates or replaces a resource |
| DELETE | Requests removal of a resource |
| TRACE | Performs a message loop-back test |
| CONNECT | Establishes a tunnel to another server |

These methods have different purposes and security implications.

### 3. What Is the HTTP OPTIONS Method?

The HTTP OPTIONS method allows a client to request information about the communication options available for a server or resource.

A server may return an `Allow` response header containing the methods it advertises for that resource.

For example:

`Allow: GET, HEAD, POST, OPTIONS`

This is an illustrative example, not a confirmed result from the lab target.

The actual methods depend on the server implementation and resource configuration.

### 4. What Is HTTP Method Enumeration?

HTTP method enumeration is the process of identifying which HTTP methods a web server advertises as available.

Security analysts perform this activity to understand the web server's exposed capabilities.

The results may reveal:

- Common HTTP methods.
- Additional methods supported by a resource.
- Methods that may require configuration review.
- Potentially unnecessary server capabilities.

The information can help identify areas requiring further security assessment.

### 5. Metasploit HTTP Options Detection Module

Metasploit provides an auxiliary scanner for HTTP OPTIONS detection:

`auxiliary/scanner/http/options`

The module is named:

`HTTP Options Detection`

Its purpose is to display available HTTP options for each target system.

It sends an HTTP OPTIONS request and examines the response provided by the web server.

The results depend on the HTTP response and the information returned by the target.

### 6. Important Module Options

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target IP address or addresses |
| RPORT | Specifies the HTTP service port |
| SSL | Enables or disables SSL/TLS |
| TARGETURI | Specifies the resource path to examine |
| THREADS | Controls concurrent scanning |
| VHOST | Specifies an HTTP virtual host |
| Proxies | Specifies an optional proxy chain |

For this lab, the intended configuration was:

- Target: `192.168.174.129`
- Port: `80`
- SSL: `false`
- Target URI: `/`
- Threads: `1`

### 7. Understanding the Allow Header

The HTTP `Allow` response header can identify methods supported by the target resource.

For example:

`Allow: GET, HEAD, POST, OPTIONS`

This indicates the methods advertised by the server for that resource.

However, an advertised method does not automatically establish that a particular operation will succeed.

Actual behavior can depend on authentication, authorization, resource configuration, and server-side restrictions.

### 8. Security Considerations

HTTP method enumeration helps security analysts identify potentially unnecessary or sensitive methods exposed by a web server.

Methods that may warrant additional review include:

- PUT, because it can be associated with resource creation or replacement.
- DELETE, because it can be associated with resource removal.
- TRACE, because it may expose information in certain configurations.
- WebDAV-related methods, because they can provide additional resource-management capabilities.

The presence of a method in an Allow header does not independently prove that the corresponding action can be performed successfully.

### 9. Application to This Lab

In Lab 07, the Metasploit HTTP Options Detection module was executed against the Metasploitable 2 target.

The target was:

`192.168.174.129`

The HTTP service port was:

`80`

The requested resource was:

`/`

The scanner processed one of one hosts but did not display an HTTP response code, Allow header, or supported method list.

The method-enumeration result was therefore inconclusive.

### 10. Conclusion

HTTP method enumeration is a reconnaissance activity used to identify the methods advertised by a web server.

Metasploit's HTTP Options Detection module provides a way to examine HTTP OPTIONS responses.

The important analytical principle is to distinguish between scanner execution, method information returned by the server, and the actual ability to perform an HTTP operation.

An absence of method information in scanner output must not be interpreted as proof that no HTTP methods are supported.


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

## Lab Objectives

### Primary Objective

To examine the HTTP communication options advertised by a web server using Metasploit's HTTP OPTIONS detection auxiliary module.

### Technical Objectives

1. Understand the purpose of HTTP in client-server communication.
2. Identify the distinction between HTTP and HTTPS.
3. Understand common HTTP request methods.
4. Explain the purpose of the HTTP OPTIONS method.
5. Understand how the Allow response header communicates supported methods.
6. Navigate Metasploit's HTTP Options Detection module.
7. Review the available scanner configuration options.
8. Configure the target host, port, and resource path.
9. Execute an HTTP OPTIONS scanning attempt.
10. Examine the response information returned by the scanner.

### Analytical Objectives

- Identify HTTP methods when they are explicitly reported.
- Distinguish advertised methods from successfully executed operations.
- Recognize potentially unnecessary HTTP methods.
- Understand the security relevance of PUT, DELETE, TRACE, and WebDAV-related methods.
- Interpret missing response information without assuming a configuration problem.
- Distinguish scanner completion from successful method enumeration.
- Record unavailable information as an investigation limitation.
- Avoid claiming that a web server is vulnerable without supporting evidence.

### Investigation Outcome

Perform a controlled HTTP OPTIONS scanning exercise against the designated Metasploitable 2 web server.

Evaluate whether the scanner returns an HTTP response code, Allow header, or list of advertised methods.

Produce an evidence-based investigation record identifying the information obtained and any limitations encountered.

File uploads, file deletion, authentication attacks, exploitation, and post-exploitation are outside the scope of this lab.

## Lab Scenario

### Background

During an earlier network reconnaissance exercise, a Metasploitable 2 virtual machine was identified as exposing an HTTP service over TCP port 80.

The presence of an HTTP service establishes that the target accepts connections on the web service port, but it does not identify which HTTP methods the server advertises.

A further examination is required to understand the communication options exposed by the web server.

### Investigation Scenario

As part of a controlled web server assessment, a security analyst is tasked with identifying the HTTP methods advertised by the Metasploitable 2 system.

The analyst uses Ubuntu WSL to communicate with the target virtual machine hosted in VMware.

After validating network connectivity and checking Metasploit's database connection, the analyst selects the HTTP Options Detection auxiliary module.

The module is configured to examine the root resource on TCP port 80 using a plain HTTP connection.

The analyst reviews the scanner output to determine whether the server discloses an Allow header or a list of supported methods.

### Investigation Tasks

The analyst will:

- Verify the target's current IP address.
- Confirm network connectivity from Ubuntu WSL.
- Review the HTTP OPTIONS detection module.
- Examine the available module settings.
- Configure the target address and HTTP port.
- Set the target resource path.
- Execute the HTTP OPTIONS scanning attempt.
- Review any returned response codes, headers, or method information.
- Document missing information and limitations.

### Assessment Boundaries

The exercise is restricted to HTTP method identification through an OPTIONS request.

No authentication attacks, file uploads, file deletion, PUT or DELETE operation testing, WebDAV exploitation, or other state-changing requests will be performed.

The analyst must distinguish between methods advertised by the server and operations that have been independently demonstrated to work.

### Expected Outcome

The analyst is expected to produce an investigation record containing the target configuration, scanner output, and an evidence-based assessment of the HTTP methods disclosed by the server.

If the scanner completes without displaying method information, that limitation must be documented rather than interpreted as proof that the server does not support HTTP methods.

The final assessment should distinguish confirmed observations, potential security considerations, and information that remains unestablished.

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

