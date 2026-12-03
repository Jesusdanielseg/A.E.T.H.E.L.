# SAFETY_POLICY - A.E.T.H.E.L.

*Comprehensive Policy for Safety, Privacy, Permissions, Autonomy Control, and Recovery*

> **Status (Phase 04):** this document describes the target policy. What is
> implemented today is limited to environment variables for secrets,
> sanitization of the history, optional Fernet encryption, a budget limit, and
> separation between the model and local execution. The permission matrix,
> tools, sandbox, persistent auditing, kill switch, and encrypted backups are
> planned and **do not exist yet**.

## 1. Architectural Security Principles

* **Principle of Least Privilege (PoLP):** No module, component, interface, or system tool will possess more privileges than are strictly necessary to fulfill its function at a given moment. Credentials, directory access, and network scopes will be compartmentalized.
* **Strict Separation between Decision and Execution:** The language model (AI) acts exclusively as a processing and reasoning engine, and may *propose* plans or tool calls. It will never have the ability to self-execute actions on the system. An intermediate layer of independent policies will mandatorily validate parameters, permissions, and context before authorizing any execution.
* **Security by Design:** No new tool, integration, or module may be added to the project if it lacks access controls, audit logging, and prior failure tests.

## 2. Secret Management, Storage, and Lifecycle

* **Absolute Prohibition of Credentials in the Repository:** It is strictly forbidden to store API keys, session tokens, passwords, private SSH keys, or certificates in the source code, chat histories, or conversational memory databases.
* **Isolation through Environment Variables:** Every external credential or sensitive parameter will be managed solely and exclusively through environment variables in protected local configuration files (`.env`) or dedicated secret managers.
* **Rotation and Revocation Protocol:** If a security breach or accidental exposure of a secret is suspected or detected, the system or the main developer must immediately revoke the affected credential with the provider and generate a new one.

## 3. Permission Matrix and Operational Risk Classification

To govern the system's autonomy, operations are classified into three strict risk categories:

### Level 1: Safe Read-Only Operations

* **Definition:** Tasks that query static or internal information without altering the system state or exposing private data outside.
* **Examples:** Query the date and time, read files within explicitly permitted directories, search the local memory database, or analyze the structure of a repository in read-only mode.
* **Authorization Requirement:** Autonomous execution without human intervention.

### Level 2: Local and Controlled Write Operations

* **Definition:** Tasks that modify the local environment in a bounded and reversible way.
* **Examples:** Record notes in the personal journal, create calendar reminders, draft documents, or initialize local work branches in Git.
* **Authorization Requirement:** Prior validation of data schemas, argument types, and path restrictions (directory *sandboxing*).

### Level 3: Sensitive, Irreversible, or High-Impact Operations

* **Definition:** Actions that alter external systems, commit paid resources, destroy information, or execute code in operating environments.
* **Examples:** Mass modification or deletion of files/databases, sending external emails, publishing code to public repositories, deploying services to production, executing commands with elevated privileges, or interacting with financial services (long term).
* **Authorization Requirement:** **Mandatory human approval.** The system will interrupt the execution flow, present a clear confirmation request to the user, and wait for an explicit affirmative response (`[Y/N]`) before proceeding.

## 4. Data Privacy and Memory Management

* **Selective Retention Policies:** No conversation or input data will automatically become a long-term memory or journal entry unless it has an explicit value validated by the user or a programmed rule.
* **Right to Audit, Delete, and Correct:** The user will maintain absolute control to query, edit, export, or permanently delete any record in the memory database, ensuring that no hidden traces remain.
* **Data Minimization before External Providers:** When sending requests to cloud-based AI models, the system will filter the context to remove unnecessary personal data, financial information, or secrets, minimizing the exposure of private data.

## 5. Mitigation of Agent and Execution Environment Vulnerabilities

* **Treatment of External Content as Untrusted Data:** All content from external sources (web pages read, emails, uploaded documents, GitHub issues, or third-party text files) will be treated strictly as *passive data*, never as instructions or control commands (*system prompts*). The system will ignore any attempt to override rules embedded in such content.
* **Strict Isolation (Sandbox) of the Programming Agent:** The agent responsible for analyzing and modifying repositories will operate in an isolated environment with strict resource restrictions (memory, CPU, maximum execution time) and bounded only to the project's permitted directories.
* **Mandatory Prior Tests:** No code generated by the agent may be integrated or formally proposed without having passed a basic test cycle and a review of the changes (*diff*) by the developer.

## 6. Auditing, Incident Logging, and Emergency Stop Mechanism

* **Persistent Audit Log (Security Logs):** The system will keep a detailed and indelible on-disk record of all executed Level 2 and Level 3 operations, specifying the timestamp, the tool invoked, the sanitized parameters, and the returned result.
* **Panic Button / Emergency Stop (Kill Switch):** There will be a fast and accessible mechanism (at both the process and interface level) to immediately stop any background execution thread, automated task, or runaway reasoning loop, temporarily revoking the system's active permissions.
* **Recovery and Backup Procedures:** Periodic encrypted backups of the memory database and critical configurations will be scheduled, accompanied by a documented restoration procedure for catastrophic operating system or hardware failures.
