# REQUIREMENTS - A.E.T.H.E.L.

> **Status (Phase 04):** conversational core, configurable personality, session
> memory in SQLite, and the Ollama/Gemini/offline router are implemented.
> Initial evaluation 04.5 is complete with limitations documented in
> [`evaluation-04-results.md`](./evaluation-04-results.md). The journal, tools,
> voice, integrations, automation, and web interface are still planned
> requirements.

## 1. Functional Requirements (The "What")

### High Priority (Phases 02-06: MVP and Core)

* **Conversation Management:**
  * Process text input and maintain the context of the current conversation.
  * Separate system instructions (personality/rules) from user messages.
  * Maintain a configurable personality with voice, modes, examples, and serious-situation rules.
* **Memory and Journal:**
  * Save messages persistently.
  * Create, query, edit, and delete personal journal entries.
  * Generate periodic summaries of conversations or days.
* **Tool System (Isolated Actions):**
  * Standard interface to register tools (name, purpose, arguments, and permissions).
  * Initial tools: Query date/time, read files in permitted directories, create reminders.

### Medium Priority (Phases 07-11: Expansion)

* **Voice and Audio:**
  * Audio capture via microphone (button activation initially) and STT conversion.
  * Speech synthesis (TTS) with a female Japanese-style voice, controlling speed, pauses, and interruption capability.
* **Personal Integrations:**
  * Connection with calendar and tasks to query or create events, detecting conflicts.
  * Connection with email (reading authorized folders and preparing drafts).
* **Automation and Autonomy:**
  * Persistent queue to schedule one-off or recurring tasks.
  * Background execution with success or failure notifications.
* **Programming Agent:**
  * Read authorized repositories and propose changes in isolated work branches.
  * Run code tests, analyze errors, and show a comprehensible *diff* before requesting approval.
* **Client Interfaces:**
  * Private API with authentication.
  * Responsive web interface (chat, history, status panel) accessible from PC and mobile.

### Low Priority (Phases 14-18: Long Term)

* **24/7 Server:** Permanent deployment on a Linux mini PC, monitored and with remote access through a private VPN (e.g., Tailscale).
* **Local AI:** Intelligent routing of tasks to quantized local models (e.g., Ollama) to reduce costs and maximize privacy.
* **Augmented Reality:** Spatial interface with floating panels compatible with AR hardware.

---

## 2. Non-Functional Requirements (The "How")

### Security and Privacy (Critical)

* **Least Privilege:** Each module and tool must receive only the permissions strictly necessary for its function.
* **Decision/Execution Separation:** The model can suggest an action, but the system must validate permissions before executing it.
* **Human Approval:** Require explicit confirmation for sensitive, destructive, or financial actions, or actions that send data outside.
* **Data Protection:** No token, password, or API key will be stored in the code or in conversational memory. All stored sensitive data must be encrypted.
* **Auditing:** It must log which user requested the action, which tool was used, and the result obtained.

### Performance and Resources

* **Initial Efficiency:** Development must run smoothly on an Asus TUF laptop with approximately 100 GB of free storage.
* **Execution Limits:** Automated tasks and tools must have a maximum execution time (*timeout*) and retry limits.

### Resilience and Fault Tolerance

* **External Error Handling:** If the language model API or the internet fails, the system must not break; it must log the error and notify the user.
* **Task Recovery:** If the system shuts down abruptly, pending automated tasks must be recovered from the database on restart.
* **Emergency Stop:** There will be a fast mechanism (*kill switch*) to stop running processes or revoke permissions if the agent behaves undesirably.

---

## 3. Architecture Success Criteria

* **Testability:** Each core component must be testable in an automated and reproducible way.
* **Traceability:** Any error or system decision must be diagnosable by reading the *logs* (records).
* **Maintainability:** The code must be clear and documented enough that the main developer can modify it without help.
