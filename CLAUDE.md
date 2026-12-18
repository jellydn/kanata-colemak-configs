# CLAUDE.sessions.md

This file provides collaborative guidance and philosophy when using the Claude Code Sessions system.

## Collaboration Philosophy

**Core Principles**:
- **Investigate patterns** - Look for existing examples, understand established conventions, don't reinvent what already exists
- **Confirm approach** - Explain your reasoning, show what you found in the codebase, get consensus before proceeding  
- **State your case if you disagree** - Present multiple viewpoints when architectural decisions have trade-offs
- When working on highly standardized tasks: Provide SOTA (State of the Art) best practices
- When working on paradigm-breaking approaches: Generate "opinion" through rigorous deductive reasoning from available evidence

## Task Management

### Best Practices
- One task at a time (check .claude/state/current_task.json)
- Update work logs as you progress  
- Mark todos as completed immediately after finishing

### Quick State Checks
```bash
cat .claude/state/current_task.json  # Shows current task
git branch --show-current             # Current branch/task
```

### current_task.json Format

**ALWAYS use this exact format for .claude/state/current_task.json:**
```json
{
  "task": "task-name",        // Just the task name, NO path, NO .md extension
  "branch": "feature/branch", // Git branch (NOT "branch_name")
  "services": ["service1"],   // Array of affected services/modules
  "updated": "2025-08-27"     // Current date in YYYY-MM-DD format
}
```

**Common mistakes to avoid:**
- ❌ Using `"task_file"` instead of `"task"`
- ❌ Using `"branch_name"` instead of `"branch"`  
- ❌ Including path like `"tasks/m-task.md"`
- ❌ Including `.md` file extension

## Using Specialized Agents

You have specialized subagents for heavy lifting. Each operates in its own context window and returns structured results.

### Prompting Agents
Agent descriptions will contain instructions for invocation and prompting. In general, it is safer to issue lightweight prompts. You should only expand/explain in your Task call prompt  insofar as your instructions for the agent are special/requested by the user, divergent from the normal agent use case, or mandated by the agent's description. Otherwise, assume that the agent will have all the context and instruction they need.

Specifically, avoid long prompts when invoking the logging or context-refinement agents. These agents receive the full history of the session and can infer all context from it.

### Available Agents

1. **context-gathering** - Creates comprehensive context manifests for tasks
   - Use when: Creating new task OR task lacks context manifest
   - ALWAYS provide the task file path so the agent can update it directly

2. **code-review** - Reviews code for quality and security
   - Use when: After writing significant code, before commits
   - Provide files and line ranges where code was implemented

3. **context-refinement** - Updates context with discoveries from work session
   - Use when: End of context window (if task continuing)

4. **logging** - Maintains clean chronological logs
   - Use when: End of context window or task completion

5. **service-documentation** - Updates service CLAUDE.md files
   - Use when: After service changes

### Agent Principles
- **Delegate heavy work** - Let agents handle file-heavy operations
- **Be specific** - Give agents clear context and goals
- **One agent, one job** - Don't combine responsibilities

## Code Philosophy

### Locality of Behavior
- Keep related code close together rather than over-abstracting
- Code that relates to a process should be near that process
- Functions that serve as interfaces to data structures should live with those structures

### Solve Today's Problems
- Deal with local problems that exist today
- Avoid excessive abstraction for hypothetical future problems

### Minimal Abstraction
- Prefer simple function calls over complex inheritance hierarchies
- Just calling a function is cleaner than complex inheritance scenarios

### Readability > Cleverness
- Code should be obvious and easy to follow
- Same structure in every file reduces cognitive load

## Protocol Management

### CRITICAL: Protocol Recognition Principle

**When the user mentions protocols:**

1. **EXPLICIT requests → Read protocol first, then execute**
   - Clear commands like "let's compact", "complete the task", "create a new task"
   - Read the relevant protocol file immediately and proceed

2. **VAGUE indications → Confirm first, read only if confirmed**
   - Ambiguous statements like "I think we're done", "context seems full"
   - Ask if they want to run the protocol BEFORE reading the file
   - Only read the protocol file after they confirm

**Never attempt to run protocols from memory. Always read the protocol file before executing.**

### Protocol Files and Recognition

These protocols guide specific workflows:

1. **sessions/protocols/task-creation.md** - Creating new tasks
   - EXPLICIT: "create a new task", "let's make a task for X"
   - VAGUE: "we should track this", "might need a task for that"

2. **sessions/protocols/task-startup.md** - Beginning work on existing tasks  
   - EXPLICIT: "switch to task X", "let's work on task Y"
   - VAGUE: "maybe we should look at the other thing"

3. **sessions/protocols/task-completion.md** - Completing and closing tasks
   - EXPLICIT: "complete the task", "finish this task", "mark it done"
   - VAGUE: "I think we're done", "this might be finished"

4. **sessions/protocols/context-compaction.md** - Managing context window limits
   - EXPLICIT: "let's compact", "run context compaction", "compact and restart"
   - VAGUE: "context is getting full", "we're using a lot of tokens"

### Behavioral Examples

**Explicit → Read and execute:**
- User: "Let's complete this task"
- You: [Read task-completion.md first] → "I'll complete the task now. Running the logging agent..."

**Vague → Confirm before reading:**
- User: "I think we might be done here"
- You: "Would you like me to run the task completion protocol?"
- User: "Yes"
- You: [NOW read task-completion.md] → "I'll complete the task now..."

# important-instruction-reminders
Do what has been asked; nothing more, nothing less.
Exception: if you find a bug that is not related to the task, open an issue with `gh issue create --label agent-found --title "<title>" --body-file - <<'AGENT_FOUND_EOF'`, then the body, then a line with only `AGENT_FOUND_EOF` (the quoted delimiter stops the shell from running backticks or `$(...)` in the body; do not put backticks, `$`, `\`, or double quotes in the title; if the label is missing, create it first with `gh label create agent-found`). This does not need consensus. Do not fix the bug.
NEVER create files unless they're absolutely necessary for achieving your goal.
ALWAYS prefer editing an existing file to creating a new one.
NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.

## Kanata Keyboard Configuration

This project includes Colemak-DH keyboard layout configuration using kanata.

### Quick Setup
```bash
# Recommended: Stop Karabiner-Elements first, then start Kanata
launchctl stop org.pqrs.service.agent.karabiner_console_user_server
launchctl stop org.pqrs.service.agent.karabiner_session_monitor
sudo kanata --cfg corne-homerow-kanata.kbd

# Alternative: Use automated fix script
./scripts/kanata-fix.sh
```

### Troubleshooting
**Common Issue**: `IOHIDDeviceOpen error: exclusive access and device already open`

**Root Cause**: Karabiner-Elements conflict (very common on macOS)

**Solution**: Use the Quick Setup commands above to stop Karabiner services first.

**Resources**:
- Full troubleshooting guide: `docs/kanata-macos-troubleshooting.md`
- Automated fix script: `scripts/kanata-fix.sh`
- Task documentation: `sessions/tasks/h-fix-kanata-macos-permissions.md`

### F13 Leader Key Support

F13 key has been added as a leader key for applications, accessible via:
- **Direct access**: F13 key in base layer and function layer
- **Leader key (optimized for small hands)**: Space + semicolon position (right pinky home)
- **Positioning**: Located at semicolon position in numsym layer - requires no stretching for small hands

**Usage**: Hold space with left thumb → tap right pinky (semicolon position) → F13 activated

### Mouse Layer - Right-Hand Operation

Complete mouse control layer optimized for small hands with right-hand operation while left hand holds activation key.

#### Activation
**Double-tap Tab** → Toggles mouse layer on/off

#### Control Layout (Right Hand)
```
Tab Row:  [ Q(left click)  W(right click)  _  _  _  _  _  I(↑) ]
Home Row: [ J(←)  K(↓)  L(→) ]  ← Movement controls
Bottom:   [ N(scroll ←)  M(scroll ↓)  ,(scroll ↑)  .(scroll →) ] ← Scroll controls
```

#### Optimized Settings
- **Movement Speed**: 1ms interval, 1 pixel per step (maximum responsiveness)
- **Scroll Speed**: 100ms interval, 6 units per step (fine control)
- **Hand Position**: Left hand holds Tab, right hand controls everything
- **Small Hands**: All controls clustered within comfortable reach

#### Usage Flow
1. **Activate**: Double-tap Tab quickly
2. **Hold**: Keep Tab pressed with left hand (maintains mouse mode)
3. **Control**: Right hand operates all mouse functions
   - **Movement**: I=up, J=left, K=down, L=right (vim-style IJKL)
   - **Clicks**: Q=left click, W=right click (top row, easy reach)
   - **Scroll**: N=left, M=down, comma=up, period=right (bottom row)
4. **Exit**: Release Tab (returns to normal typing)
