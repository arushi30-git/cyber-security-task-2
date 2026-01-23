This project demonstrates the implementation of basic Operating System security and hardening techniques on an Linux virtual machine. The goal was to secure the system by applying the Principle of Least Privilege, managing file permissions, and configuring network security.
Based on the task requirements, I performed the following security actions:
User Management: Verified the distinction between standard users and administrative (root) privileges.
Access Control: Used sudo for all administrative tasks to ensure the system follows the principle of least privilege.
File Security: Audited and modified file permissions using chmod and chown to restrict unauthorized access to sensitive data.
Network Protection: Enabled and configured the UFW (Uncomplicated Firewall) to block unsolicited incoming traffic.
Service Hardening: Identified all active system services and disabled unnecessary ones (such as printing or bluetooth) to reduce the system's attack surface.
Tools Used that I have used:
VirtualBox: To host the Linux environment.
Linux: The primary operating system for security testing.
Linux Terminal: Used for all command-line security configurations.
