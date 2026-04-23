## Founder Approval Required 
- Pricing changes 
- New acquisition channel launches 
- Product scope expansion 
- Changes to compliance interpretation policy 
- Changes to global reminder cadence 
- Any material increase in AI or infra spend 

## CEO Approval Required 
- Priority changes across teams 
- Hiring or removing agents 
- Major workflow changes 
- Escalations from Operations or QA 

## Compliance QA Approval Required 
- Any release affecting gap detection logic 
- Any release affecting document interpretation 
- Any wording that could imply certification or legal assurance 
- Any workflow that could surface a “no issues detected” result 

## Separation of Duties 
- Document Processor cannot approve extracted data 
- Operations Lead cannot approve its own risk logic 
- Growth Lead cannot approve trust-sensitive claims 
- CTO cannot define compliance rules 
- Compliance QA cannot ship changes alone 

## Escalation Logic 
1. Low-confidence extraction -> Compliance QA 
2. Ambiguous record status -> Compliance QA 
3. Workflow failures or missed reminders -> Operations Lead 
4. Systemic trust risk -> CEO 
5. Legal-risk ambiguity, pricing, or scope expansion -> Founder