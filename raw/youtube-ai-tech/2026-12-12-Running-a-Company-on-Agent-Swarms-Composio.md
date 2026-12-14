# What It Takes to Run a Company on Agent Swarms (Karan Vaidya, Composio)

**Channel:** AI Engineer
**Published:** 2026-12-12
**Source:** https://www.youtube.com/watch?v=UexsaUJzmjg

## TL;DR
Composio runs security, SRE, go-to-market, and hiring on agent swarms sharing one loop: trigger, fan out one agent per surface area, judge, page a human. The hard parts are scoped credentials and a firewall against prompt injection, because swarms read untrusted text.

## Key Takeaways
- Company work is harder to automate than code: context is spread over about 100+ apps, no tests, no undo.
- Pattern: trigger (cron or event such as deploy) then fan-out, one agent per surface (Datadog, CloudTrail, Cloudflare logs) to avoid attention conflicts, then judge, then report to a tagged human.
- Security swarm: parent swarm every 3 hours scans CVE feeds, vendor and GitHub advisories, breach write-ups. Child swarm every 30 minutes maps audit logs to attack patterns, pages on suspicion, queues low-confidence items for a morning digest.
- SRE swarm triggered on deploys, env var and config changes (claimed about 70% of incidents). Posts rollback recommendations in Slack to the deploy owner.
- Claimed Mandiant stats: time from patch to exploitation went from 63 days to minus 7, 80 to 90% of attacks agent-run, attacks complete in 4 to 6 hours.
- Rules: minimal granular access (never write to prod), a protection layer for untrusted inputs, outbound action blocking, one surface per agent.
- Composio says its firewall learned from 1.5B tool executions last month and uses small language models to detect injections.

## Architecture & Optimization Mechanics
- Small classifier models in front of a big agent are a routing pattern: cheap model gates what reaches the expensive one.
- Event-triggered fan-out with tight context per agent keeps token cost per surface bounded and avoids cross-contamination.
- Parent/child cadence (3h scan, 30min act) splits slow world-knowledge from fast local monitoring.

## Grounded Context (Web Enrichment)
I could not find independent coverage of Composio's firewall or the swarm results. The Mandiant statistics are quoted secondhand and sound aggressive. Treat them as directional, since a negative time-to-exploit reflects exploits observed before patches, not typical enterprise reality. This is also a vendor pitch for its own connectivity and firewall product, so the "a firewall is a must" conclusion is conflicted.

## Real-World Application / Actionable Step
- Any monitoring agent you build over logs or feeds needs read-only scoped tokens and an input sanitizer before the LLM sees text.
- Adopt one-agent-per-surface and a human-paging threshold with a morning queue for low-confidence items.
- Consider a small distilled injection classifier as a gate in front of your tool-using agents.
