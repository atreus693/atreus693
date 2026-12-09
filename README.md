# Navaneeth K.

I build small security labs to answer practical questions about Windows telemetry. My work here focuses on writing detections, testing when they fire, and tracing alerts back to the underlying events.

## Featured investigation

Four failed network logons reached a file server in 15 seconds. Eight seconds later, the same account signed in successfully. My Windows SOC lab uses Wazuh to detect the burst and identifies the session an analyst should examine next.

[Read the incident timeline](https://github.com/atreus693/windows-soc-lab/blob/main/investigation.md) · [Inspect the correlation rule](https://github.com/atreus693/windows-soc-lab/blob/main/rules/windows_signin.xml) · [Review all eight test cases](https://github.com/atreus693/windows-soc-lab/blob/main/evidence/validation.json)
