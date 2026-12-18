# MAC-Changer-Network-Security
Splunk-Based Security Log Analysis &amp; Threat Detection using Splunk Enterprise SIEM. Includes security log monitoring, failed login detection, brute-force analysis, suspicious IP investigation, SPL queries, SOC dashboard creation, and security alert configuration.
MAC Changer for Enhanced Network Security

Project Overview

This project focuses on understanding MAC addresses, MAC address spoofing, and network security using Kali Linux. It demonstrates how to inspect a network interface's MAC address, modify it in an authorized lab environment, detect MAC address changes, and restore the original MAC address.

Project Objectives

- Understand MAC addresses and their role in network communication.
- Learn MAC address spoofing techniques.
- Change MAC addresses using MAC Changer.
- Observe and detect MAC address modifications.
- Restore the original MAC address.
- Understand security risks and defensive measures related to MAC spoofing.

Tools and Technologies

- Operating System: Kali Linux
- Tool: MAC Changer (macchanger)
- Language: Bash Shell Scripting
- Commands: ip, macchanger
- Environment: Authorized Cybersecurity Lab

Project Workflow

1. Baseline Identification: Identify the network interface and record its original MAC address.
2. MAC Address Modification: Change the MAC address in the authorized lab.
3. Observation: Verify the modified MAC address.
4. Detection: Identify and analyze MAC address changes.
5. Alert: Document detected modifications and security observations.
6. Restoration: Restore the original MAC address.
7. Verification: Confirm that the original MAC address has been restored.

Practical Commands

Check network interfaces:

ip link show

Check the current MAC address:

macchanger -s eth0

Generate a random MAC address:

sudo macchanger -r eth0

Restore the permanent MAC address:

sudo macchanger -p eth0

Note: Replace eth0 with the actual network interface name.

Key Learning Outcomes

- Understanding MAC address functionality.
- Practical knowledge of MAC address spoofing.
- Network interface configuration.
- MAC address change detection.
- Network security analysis.
- Ethical and legal implications of MAC spoofing.

Security Recommendations

- Do not rely only on MAC address filtering for network security.
- Monitor unexpected MAC address changes.
- Use strong authentication mechanisms.
- Implement network access control.
- Investigate suspicious network activities.

Project Evidence

This repository includes:

- Final Project Report (PDF)
- Project Presentation (PPTX)
- Business Case Source (PDF)
- Evidence Appendix (PDF)
- MAC Detection Script (SH)
- Final Submission Checklist (PDF)
- Practical Evidence Screenshots

Conclusion

This project provided practical knowledge of MAC address spoofing, MAC change detection, and network security. It helped me understand how MAC address modifications can affect network security and the importance of monitoring and verification.

Disclaimer

This project was performed for educational purposes in an authorized lab environment. It should not be used on networks or devices without proper permission.

Author

Bhavya Nagooru

Cybersecurity | Network Security | SOC Analyst L1
