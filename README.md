
# Secret Recipe: Registry Forensics Investigation

**Read the full report: https://lm-seabra.github.io/secret-recipe-registry-forensics/**

An insider-threat investigation based on Windows registry evidence. I analysed six registry hives from a suspect's laptop, rebuilt a timeline of his activity and documented the findings. This is the final project of my Ironhack Cybersecurity bootcamp, built on the TryHackMe room [Secret Recipe](https://tryhackme.com/room/registry4n6).

## The case

A trusted IT employee is suspected of stealing a secret recipe. The disk shows nothing obvious, so the evidence has to come from the registry: what ran, what was opened, what was searched and which accounts exist.

## What I found

- **Backdoor account.** A local account named `bdoor` (RID 1013) was created on 2022-10-04, alongside `art-test` (RID 1012), on a machine named JAMES with 7 local accounts in total.
- **VPN use.** ProtonVPN was connected once, on 2022-10-12, for about 6 minutes in focus.
- **Restricted share.** A third network share points to `C:\RESTRICTED FILES`.
- **Searches and files.** The suspect searched for "recipes", "recipe", "netcat" and "secret files", and opened `secret-recipe.pdf` and `secret-code.txt` shortly before a newest-opened file called `case`.
- **Tools run.** PowerShell (three entries including ISE), Wireshark, and Everything.exe, which ran once from the Administrator's Downloads folder.

## Method

Four phases across the SAM, SYSTEM, SOFTWARE and NTUSER.DAT hives, using Registry Explorer v1.6.0.0: accounts, network and system configuration, user activity, and execution evidence. The report maps the behaviour to MITRE ATT&CK, lists detection opportunities and states what the evidence cannot prove.

## Limits

- The scenario is fictional and comes from a training lab. The findings demonstrate method, not a real case.
- Registry evidence shows activity on a machine. It does not show who was at the keyboard or whether data left the network.
- The lab VM's time zone was not recorded, so timestamps are reported as the registry shows them.

## Files

```
index.html          the report page
assets/style.css    styles
assets/img/         screenshots (Figures 1 to 10)
```

Author: Lourenço Seabra
