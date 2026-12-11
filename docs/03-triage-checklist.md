# 3. SOC L1 triage checklist

Answer these for every alert you investigate, in this order.

## 1. What fired?
- Rule ID, description and level
- Agent name and IP
- Timestamp (and time zone)
- MITRE ATT&CK technique, if listed

## 2. Who and from where?
- Source IP and destination host
- User or account involved
- Is the source internal, external or a known scanner?

## 3. Is it real?
- Does the raw log in the alert detail support the rule's claim?
- Is there a normal explanation (maintenance, user typo, scheduled job)?
- Does the same event appear in the source system (for example Windows Event Viewer, `/var/log/auth.log`)?

## 4. What is the scope?
- Search for other events from the same source IP, user and agent in the surrounding period.
- Did a successful login follow the failures?
- Did the same source touch other agents?

## 5. Verdict
- **True positive:** malicious or policy-violating activity confirmed
- **Benign true positive:** real event, authorised (for example your own lab test)
- **False positive:** rule fired incorrectly
- **Needs escalation:** unclear or high impact, hand to L2 with notes

## 6. Action and record
- Immediate action taken (block, disable account, isolate host) or recommended
- Escalation target and reason
- Incident note written with evidence and timeline
- Tuning idea (threshold, suppression, extra log source)
