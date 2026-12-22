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

## Featured

**[Hot Shelf](https://github.com/ThiagoCh1/hot-shelf)**: an AI vision agent that scores fresh produce displays from store cameras and flags when to restock. First place at the AI @Retail Hackathon, SONAE × 42 Porto (team project).

**[call me maybe](https://github.com/ThiagoCh1/42-call-me-maybe)**: function calling with a 0.6B language model. Constrained decoding blocks every token that would break the format, so the output is always valid JSON that follows the function schema.

**[Codexion](https://github.com/ThiagoCh1/42-codexion)**: a concurrency simulation in C, where every coder is a thread competing for shared dongles. FIFO or earliest-deadline-first queues decide who goes next, with no deadlocks and no polling.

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
| [call me maybe](https://github.com/ThiagoCh1/42-call-me-maybe) | Turning natural language into typed function calls with a small LLM and constrained decoding |
| [Codexion](https://github.com/ThiagoCh1/42-codexion) | A dining philosophers relative in C with POSIX threads, fair scheduling and a burnout monitor |

</details>

> [!NOTE]
> My professional automation is client work and stays private. The public repos here are 42 Porto and personal projects.

<p align="center">
  <a href="https://www.linkedin.com/in/thiago-chico/">LinkedIn</a>
</p>
