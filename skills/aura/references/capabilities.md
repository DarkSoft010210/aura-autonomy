# Capability adaptation
The host controls model selection, reasoning level, permissions, context and scheduling. A skill cannot override them. Detect what is actually exposed in the current session; do not infer access from product names or subscription.

Chat: use available tools and answer or create deliverables in the session. Use explicit plugin invocation if needed. No promise of local-device control or background continuation.
Work: use authorized workspace/cloud computer and native subagents only when available; verify outputs. Use hooks and connected devices only if this session exposes them. Distinguish installation, availability, invocation and successful execution.
Codex local: follow existing repository and global instructions; use shell/tests/files, native skills and available subagents. Do not change global configuration, approval modes or sandbox permissions without authorization. If no plugin activation, use the baseline adapter or repo skill.
Codex cloud: use repository instructions and supported environment tools; do not assume local home-directory config, device access or network. Report tests that cannot run.
Dot: use its existing authorized tools and durable tasks only if supported. Respect its custom rules. Do not assume a skill is always active or that Work/Codex delegation is exposed. Maintain concise approved state if continuation is needed.

In every host: prefer a useful partial result over repeated tool failures; ask for only the missing prerequisite when needed. Never fabricate actions, tests, agents or scheduled work.
