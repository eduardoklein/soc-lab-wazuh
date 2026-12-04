# 6. Lessons learned

- What was hard:

  I had some difficulty finding the right information in the logs, but this was my first time in a lab that I built myself. It was also hard at first not to escalate something simple. When a login attempt failed several times in a row, I assumed right away that it was brute force with an adversary on the other side.

- What surprised me:

  **Successful sudo**

  I ran a successful sudo command as a test, but it generated no alert. I think this is normal: every day, depending on the size of the company, hundreds of sudo commands run. If our SIEM alerted on every single one of them, no SOC analyst could do their job, because the SIEM would be flooded with alerts. A rule worth creating would alert when a user succeeds with sudo after many failed attempts.

- What I would do next:

  I will add a Linux VM to get to know the system better (I have experience with Linux, but I do not use it every day), and I will try phishing labs too. I struggled a little with consistency in my investigations, so I will use the new investigation template for all future investigations.
