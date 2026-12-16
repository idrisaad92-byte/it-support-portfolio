Project 05 – Windows Network Configuration & Diagnostics

1. Project Overview

This project focuses on inspecting Windows network configuration and troubleshooting network connectivity.

Objective: Verify IP configuration, test local and external connectivity, investigate DNS resolution, and validate HTTPS connectivity.

2. Network Configuration

The following command was used:

ipconfig /all

Parameter	Result
IPv4 Address	192.168.1.47
Subnet Mask	255.255.255.0
Default Gateway	192.168.1.1
DHCP	Enabled
Preferred DNS	8.8.8.8
Alternate DNS	8.8.4.4

3. Network Connectivity Tests

Test 1 – Default Gateway

Command:

ping 192.168.1.1

Result:

* 4 packets sent.
* 4 packets received.
* 0% packet loss.
* Average response time: 3 ms.

Conclusion: Local network connectivity was successful.

Test 2 – External IP Connectivity

Command:

ping 8.8.8.8

Result:

* 4 packets sent.
* 4 packets received.
* 0% packet loss.
* Average response time: 25 ms.

Conclusion: External IP connectivity was successful.

4. DNS Troubleshooting

The following command was used:

nslookup google.com

An initial DNS timeout was observed. Subsequent resolution attempts were successful.

DNS Server Configuration

Command:

Get-DnsClientServerAddress -AddressFamily IPv4

Wi-Fi adapter:

* 8.8.8.8
* 8.8.4.4

Ethernet adapter:

* 192.168.1.1

IPv6 DNS configuration on Wi-Fi:

* fe80::1

Direct Google DNS Test

Command:

nslookup google.com 8.8.8.8

Result: Successful DNS resolution.

IPv6 DNS Test

Command:

nslookup google.com fe80::1

Result: Successful DNS resolution.

Both IPv4 and IPv6 DNS resolution were verified.

5. HTTPS Connectivity Test

Command:

Test-NetConnection google.com -Port 443

Result:

TcpTestSucceeded : True

Conclusion: A TCP connection to Google’s HTTPS port (443) was successfully established.

6. Troubleshooting Summary

The diagnostic process confirmed:

* Successful communication with the default gateway.
* Successful external IP connectivity.
* Working IPv4 DNS resolution.
* Working IPv6 DNS resolution.
* Successful HTTPS connectivity.

An initial DNS timeout was observed, but subsequent DNS queries completed successfully. No persistent DNS failure was identified during testing.

7. Tools Used

* Windows 11 Pro
* PowerShell
* ipconfig
* ping
* nslookup
* Get-DnsClientServerAddress
* Test-NetConnection

8. Skills Demonstrated

* IPv4 network configuration analysis.
* DHCP configuration verification.
* DNS troubleshooting.
* IPv4 and IPv6 DNS testing.
* Network connectivity diagnostics.
* HTTPS connectivity verification.
* PowerShell command-line administration.
