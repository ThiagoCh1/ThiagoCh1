<h1 align="center">Thiago Chicó</h1>
<p align="center">
  <b>Infrastructure automation · IT resilience · AI-first engineering</b><br>
  Porto, Portugal
</p>

---

```yaml
# whoami.yml
- name: Thiago Chicó
  hosts: localhost
  vars:
    day_job: Kyndryl          # infrastructure automation & disaster recovery for banking systems
    studying: Software Engineering @ 42 Porto
    curious_about: [quantum computing, cryptography]
  tasks:
    - name: Automate anything I have to do twice
      ansible.builtin.debug:
        msg: "Manual and repeatable means it should be a playbook."

    - name: Make recovery boring
      ansible.builtin.debug:
        msg: "Plan it, test it, measure it against RTO and RPO."
```

## Toolbox

| | |
|---|---|
| **Automation** | Ansible · AWX / Ansible Automation Platform · Python · PowerShell · Shell |
| **Platforms** | Linux · Containers · Google Cloud · AWS · IBM z/OS |
| **Code** | Python · C · SQL |
| **Workflow** | Git · GitHub Copilot · AI agents |
| **Data** | Power BI (DAX, Power Query) |

## How I build with AI

```mermaid
flowchart LR
    A[Predict what it should do] --> B[Generate with AI]
    B --> C[Read every line]
    C --> D[Test]
    D --> P([passes]) --> E[Keep the evidence]
    D --> F([fails]) --> A
    classDef pass stroke:#3fb950,stroke-width:2px,color:#3fb950
    classDef fail stroke:#f85149,stroke-width:2px,color:#f85149
    class P pass
    class F fail
```

AI writes a lot of my first drafts. None of it ships without going through this loop.

## Featured

**[Hot Shelf](https://github.com/ThiagoCh1/hot-shelf)**: an AI vision agent that scores fresh produce displays from store cameras and flags when to restock. First place at the AI @Retail Hackathon, SONAE × 42 Porto (team project).

<details>
<summary><b>42 Porto track</b></summary>

<br>

| Project | What it is |
|---|---|
| [libft](https://github.com/ThiagoCh1/42-libft) | My own C standard library |
| [ft_printf](https://github.com/ThiagoCh1/42-ft-printf) | A `printf` rebuilt from scratch with variadic functions |
| [get_next_line](https://github.com/ThiagoCh1/42-get-next-line) | Reading a file line by line from a file descriptor |
| [push_swap](https://github.com/ThiagoCh1/42-push-swap) | Sorting two stacks with a limited instruction set, in as few moves as possible |
| [A-Maze-ing](https://github.com/ThiagoCh1/42-a-maze-ing) | A maze generator packaged as a pip-installable Python library, with an interactive terminal view (pair project) |

</details>

> [!NOTE]
> My professional automation is client work and stays private. The public repos here are 42 Porto and personal projects.

<p align="center">
  <a href="https://www.linkedin.com/in/thiago-chico/">LinkedIn</a>
</p>
