# D-CARE VM

**A sealed virtual computer in which researchers can use AI agents for registry research, kept apart from patient
data and from everything else on their work laptop.**

> This page describes the project. The VM image and its code are shared only within the
> **CLL Laboratory, Department of Haematology, Rigshospitalet** (Copenhagen).

| | |
|---|---|
| **Where** | CLL Laboratory (PI: Carsten Utoft Niemann), Rigshospitalet, for the DALY-CARE research group |
| **My role** | Designed and built it, 2026 |
| **Stack** | Ubuntu VM (VMware) · Packer and shell provisioning · Claude Code · Python · R |

---

## The problem

AI coding agents are not just chatbots: they run programs, read and change files, and use the internet with the
user's own access. On a hospital researcher's laptop that access includes e-mail, network drives, saved passwords and
an open remote-desktop session to the secure environment that holds the patient data. An agent that makes a mistake,
or is misled by instructions hidden in a web page or a paper, could act on any of it.

## The solution

The agents work inside a separate, sealed computer that runs in a window on the same laptop. Researchers keep working
with real data through the secure environment as before, and use the agents next to it.

```mermaid
flowchart LR
  subgraph laptop["Work laptop"]
    direction TB
    host["E-mail · documents · passwords"]
    sec["Secure environment<br/>(real patient data)"]
    subgraph vm["D-CARE VM (sealed)"]
      direction TB
      agent["AI agents"]
      kb["Lab papers · lab code ·<br/>mock data"]
    end
  end
  net(("Internet"))
  vm ==>|"internet only"| net
  vm -.-x|"no access"| host
  vm -.-x|"no access"| sec
```

**How the two are kept apart**

- **A wall around the VM:** no shared folders, drag and drop, USB, audio or Bluetooth, and a firewall that blocks the
  laptop and local network. Only text can be copied out of the VM.
- **Real data never comes in:** agents write and test analysis scripts on **mock data** with the same structure as the
  registry. Researchers run the finished script in the secure environment themselves and bring back only approved
  aggregate results.
- **A privacy guard as a second safety net:** a built-in checker stops personal identification numbers, rows of patient
  data and passwords before they reach the AI service or GitHub, on every message, file read, commit and push.

## What is inside

| | |
|---|---|
| **AI agents, already instructed** | They know the registry, the lab's conventions and the privacy rules, explain in plain language, and ask before writing code or changing anything |
| **The lab's knowledge** | The group's papers, the lab's code and documentation, PubMed, and two sets of mock registry data |
| **Ready-made workflows** | Research questions, literature searches with a search record, dataset discovery, privacy checks |
| **The lab's tools** | [Data Hunter](https://github.com/RH-CLL-LAB/data_hunter) (licence-first dataset discovery), dataSmith (synthetic and mock data), the privacy guard, R and report tools |
| **Backup and updates** | One-click backup and restore, protected with the user's own password; updates delivered as signed packages |

It is built automatically for both Apple-silicon Macs and Intel/Windows laptops, with a step-by-step manual for
users and a build guide for administrators.

## What I did

- Designed the separation model and the privacy rules
- Built the VM images, the privacy guard (data_guard), the agent instructions and workflows, the signed update mechanism
  and the user and administrator manuals

## Related

- [Data Hunter](https://github.com/RH-CLL-LAB/data_hunter): licence-first dataset discovery, used inside the VM
- [dataSmith](https://github.com/nikolatom/dataSmith): synthetic and mock health data, used inside the VM
- Profile: [github.com/nikolatom](https://github.com/nikolatom) · [LinkedIn](https://www.linkedin.com/in/nikola-tom-682921159)
