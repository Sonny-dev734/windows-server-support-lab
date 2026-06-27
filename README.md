\# windows-server-support-lab



\## Goal

Demonstrate Windows Server support basics: local user/group management, folder permissions, and Windows log export evidence.



\## Lab

\- OS: Windows Server 2019 (VirtualBox VM)

\- Focus: local accounts + evidence from Windows logs



\## Actions performed

\- Created local group: SupportG

\- Created local user: supportuser

\- Added supportuser to SupportG

\- Tested interactive login as supportuser

\- Exported evidence logs from Event Viewer (Security/System) to CSV



\## Evidence

\- `results/system-events.csv`



