## 🛡️ Azure SIEM Lab Project

A practical cybersecurity project focused on building a Security Operations Center (SOC) environment using Microsoft Azure and Microsoft Sentinel. The goal of this project is to create a real‑world SIEM setup to monitor, collect, and analyze security events for learning and resume‑building purposes.

## 📦 Technologies

- `Azure Cloud`

- `Microsoft Sentinel`

- `Virtual Machines (VMs)`
  
- `Azure Monitor Agent`
  
- `Security Event Rules`


## 🦄 Features

Here's what this project demonstrates:

- **Cloud Setup:** Use a free Azure account to host VMs and Sentinel for security monitoring.

- **SIEM Deployment:** Deploy Microsoft Sentinel in Azure to centralize log collection and incident analysis.

- **Event Monitoring:** Collect and monitor Windows security events from a VM.

- **Alerting:** Configure detection rules to generate alerts for specific security activities (e.g., RDP login events).

- **Incident Review:** Validate alerts and review generated incidents in Sentinel.

## 👩‍💻 The Process

I started by signing up for a free Microsoft Azure account and creating a resource group to house all project components.

Next, I set up a Virtual Machine in Azure with Windows and configured it with RDP access so I could simulate real login activity.

Then, I deployed Microsoft Sentinel and linked it to a Log Analytics workspace. This workspace collects and stores security log data that Sentinel uses for detection and analysis.

After that, I installed the Azure Monitor Agent on the VM and created data connectors so event logs from the VM would flow into Sentinel.

<img width="2282" height="781" alt="image" src="https://github.com/user-attachments/assets/e32ec818-0f58-4833-b37f-849626c0c24a" />

I defined data collection rules to filter and collect relevant Windows security events, such as successful remote logins, and validated them by signing into the VM and checking that alerts were generated.

Throughout the process, I documented configuration steps, event rule settings, and validation results so I could repeat or troubleshoot the setup later.

By the end of the project, I had a functioning cloud‑based SIEM lab with event collection, alerting, and incident monitoring and I gained hands‑on experience with security logging, detection rules, and Azure SIEM tools.

<img width="2282" height="788" alt="image" src="https://github.com/user-attachments/assets/d9fd061f-a79d-4dea-9a97-90088c6076aa" />


## 📚 What I Learned

- **Cloud Security Architecture:** How to structure a SIEM lab in a cloud environment.

- **Log Collection:** Using analytics workspaces and agents to collect logs from remote systems.

- **Security Alerts:** Configuring rules to detect meaningful events like login behavior.

- **Incident Review:** Understanding how alerts turn into incidents in a SIEM dashboard.

## 💭 Future Improvements

- Add threat intelligence feeds for enriched alerting.

- Integrate additional VMs and operating systems.

- Build playbooks for automated response.




