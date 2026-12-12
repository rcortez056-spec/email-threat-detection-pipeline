# Email Threat Detection Pipeline (Simulation)

A browser-based simulation of a five-node email threat-triage flow: header authentication check, intent confidence threshold, rules, archive, and escalation. It runs on scripted test scenarios to show how the stages fit together.

Built by **Ramon Cortez**

**Status:** Prototype. This is a simulation, not a working detector. Real DKIM and SPF verification and an intent classifier are planned but not yet implemented.

---

## Pipeline Stages (as simulated)

1. **Node 1, header verification:** Shows the sender, domain and DKIM/SPF result for each scripted scenario. The results are fixed values in the demo, not verified from raw headers. A failed check quarantines the email immediately.
2. **Node 2, intent engine:** Shows a confidence score per scenario and compares it to a 90% threshold. The scores are hardcoded, not produced by a model.
3. **Node 3, rules:** Shows which playbook a scenario would trigger (incident response, compliance, or auto-archive) from the scenario's fixed severity label. The 0.87 compliance scenario is below the 90% threshold and is shown as unclassified in Node 2, but still follows its severity label here.
4. **Node 4, archive:** Shows the archive and audit entries for emails that pass. Nothing is stored anywhere.
5. **Node 5, escalation:** Shows the escalation step. No real review queue is connected.

## Planned Work

- Replace scripted header checks with real DKIM and SPF verification on raw email headers.
- Build and test an intent classifier, with documented test cases and a confidence threshold.
- Connect escalation to a real review queue and document the audit log format.

## Design Principles

- **Deterministic checks first:** Authentication checks should run before any probabilistic model.
- **Inspectable:** Every stage and threshold is visible in the code.
- **Complements existing tools:** Mature filters such as SpamAssassin and Rspamd already do DKIM/SPF checks and spam scoring. This project is a reference design for the triage flow, not a replacement for them.

## License

MIT

---

[Live Demo](https://ramon-email-threat.netlify.app)
