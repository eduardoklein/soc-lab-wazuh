# 6. Lessons learned

- What was hard:
- What surprised me:

  **Successful sudo**

  I ran a successful sudo command as a test, but it generated no alert. I think this is normal: every day, depending on the size of the company, hundreds of sudo commands run. If our SIEM alerted on every single one of them, no SOC analyst could do their job, because the SIEM would be flooded with alerts. A rule worth creating would alert when a user succeeds with sudo after many failed attempts.

- What I would do next (for example: add a Linux VM, custom rule, active response):
