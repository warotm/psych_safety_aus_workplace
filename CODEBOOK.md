# Dataset Codebook

## Methodology

### Anonymization Approach

This dataset applies systematic anonymization to protect participant identities while preserving narrative integrity for research purposes.

**What was changed:**

- All company names replaced with pseudonym "AusSkyTaker"
- Email domains updated to match pseudonym (@ausskytaker.com.au)
- Most individual names replaced with Westernized pseudonyms
- Specific monetary amounts adjusted (+/- ~15%) to prevent identification
- Project and program names generalized or substituted

**What was retained:**

- Timeline dates preserved for contextual accuracy
- Original email/chat formatting maintained
- Document structure and communication flow intact
- Some individuals retain their professional names (see below)

**What was removed entirely:**

- References to specific internal events that could identify the organization
- "Key excerpts" callout sections (to prevent bias in interpretation)

### Name Retention Notes

Consistent with participant preferences, certain key individuals retain their original professional names in this dataset. All other participants are identified by pseudonyms. This decision was made to preserve professional attribution while maintaining overall anonymity for supporting participants.

## Timeline of Events

### September 2023: Onboarding Phase

Subject joins company under initial management. Correspondence shows proactive support, clear onboarding instructions, and welcoming team introduction. Establishes baseline psychological safety indicators.

### June-July 2024: Visa Sponsorship Initiation  

New manager begins sponsorship process for permanent residency. Email correspondence documents subject's engagement with migration agent options and preference ranking of visa subclasses. Demonstrates ongoing professional relationship under changed management.

**Key document types:** Personal notes, forwarded emails from migration agents, preference communications.

### October 2024: Medical Accommodation Request

Subject diagnosed with Guillain-Barré syndrome (GBS). Doctor's recommendations for flexible work arrangements submitted through formal HR channels. Bureaucratic requirements imposed despite documented medical need.

**Research significance:** Illustrates gap between policy procedure and compassionate accommodation during health crisis.

### March 2025: Workplace Incident and Formal Escalation

Two-part documentation:

1. **March 14**: Team chat discussion escalates into interpersonal conflict between subject and manager
2. **March 17**: Subject files formal complaint with HR and senior leadership citing inappropriate managerial behavior

Investigation conducted over two-week period, concluded March 28 with standard HR communication confirming matter resolved.

## Organizational Structure (as documented in materials)

```
David Thompson (Acting CEO)
  └── Andrew Roberts (Director)  
       └── Peter Nguyen (Software Engineering Manager)
            ├── Warot Mai Makarananda (Software Engineer) - case subject
          ├── Timothy Brown (Software Engineer)
          ├── Christopher Wong (Software Engineer)
          ├── Daniel Kim (Software Engineer)
          ├── Steven O'Connor (Software Engineer)
          └── Rahul Patel (Machine Learning Engineer)

Rachel Walsh (Software Engineering Manager, 2023)
    - Subject's original manager, departed before incident period

Michael Chen (Data Engineer)
    - Subject's onboarding buddy (Sep 2023)

Rebecca Martinez (HR Manager)
    - Managed formal complaint investigation (Mar 2025)
```

**Note:** Names shown are pseudonyms.

## Psychological Safety Framework

This analysis applies Amy Edmondson's definition of psychological safety: **"a shared belief that the team is safe for interpersonal risk-taking"** [Edmondson, 1999].

**Classic Definition (Academic):** Group members' perceptions of consequences of interpersonal risk-taking—specifically, whether speaking up, asking questions, or admitting mistakes will result in punishment, embarrassment, or rejection.

**Operationalized Indicators (Applied to this dataset):**

- **Question-asking comfort:** Willingness to seek clarification without fear of appearing incompetent
- **Mistake admission:** Freedom to acknowledge errors without punitive consequences
- **Voice behavior:** Ability to raise concerns about processes, decisions, or interpersonal dynamics
- **Boundary testing:** Permissible challenge of authority or status quo

**Observed Trajectory in This Case:**

- Rachel Walsh era (2023): Indicators consistent with high psychological safety
- Peter Nguyen era (2024-2025): Declining indicators, culminating in formal complaint requiring external escalation

**Citation:** Edmondson, A. (1999). Psychological Safety and Learning Behavior in Work Teams. *Administrative Science Quarterly*, 44(2), 350-383.

## Document Descriptions

### 01_Email_Onboarding.md (2023-09-25)

**Content:** Three-email chain between subject, original manager, and onboarding buddy  
**Participants:** Warot Mai Makarananda, Rachel Walsh, Michael Chen  
**Research value:** Establishes baseline psychological safety under supportive management; contrasts with later period behavior

### 02_Email_VisaSponsorship.md (2024-06-29)

**Content:** Email correspondence about migration agent selection and visa subclass preferences  
**Participants:** Warot Mai Makarananda, Peter Nguyen
**Context:** Personal notes integrated with formal email to manager  
**Research value:** Demonstrates immigrant worker's engagement in sponsorship process; shows professional communication under changed management

### 03_Email_GBS_Coordination.md (2024-10-25)

**Content:** Email forwarding doctor's accommodation recommendations, HR policy response  
**Participants:** Warot Mai Makarananda, Peter Nguyen, Rebecca Martinez
**Research value:** Illustrates bureaucratic barrier to medical accommodation; shows gap between documented need and policy process

### 04_Email_FormalComplaint.md (2025-03-17)

**Content:** Complete email chain: formal complaint submission, HR investigation conclusion, subject's final acknowledgment  
**Participants:** Warot Mai Makarananda, Peter Nguyen, Rebecca Martinez, David Thompson, Andrew Roberts, team members CC'd  
**Research value:** Documents individual courage in speaking up despite fear of retaliation; shows organizational complaint resolution procedure

### 05_ChatLog_ManagerIncident.md (2025-03-14)

**Content:** Complete team chat transcript showing incident escalation; includes nested private message quoted publicly  
**Participants:** Peter Nguyen, Warot Mai Makarananda, Timothy Brown, and others mentioned  
**Research value:** Primary evidence of workplace conflict; demonstrates communication breakdown between manager and direct report

## Data Processing Log

| Change Category | Files Affected | Anonymization Rationale |
|-----------------|----------------|-------------------------|
| Company identifiers (names) | All files | Prevent organizational identification |
| Email domains | 01, 02, 03, 04 | Domain consistency with company pseudonym |
| Recognition program names | 01, 04 | Program name anonymization |
| Project/technical initiative names | 02, 05 | Technical work generalization |
| Monetary values (prizes, savings) | 01, 02 | Numerical adjustment for privacy |
| Internal event references | None (removed) | Remove contextual identification markers |

**Note:** Original values have been replaced with functionally equivalent pseudonyms. Exact mappings are retained in secure internal reference files and not publicly distributed.

## Document Relationships

```
01_Onboarding ──→ 02_VisaSponsorship ──→ 03_GBS_Coordination
      │                 │                     │
      ↓ (manager change) ↓                    ↓
   Rachel Walsh      Peter Nguyen       Peter Nguyen continues
                      
03_GBS_Coordinator ──→ 05_ChatLog_Incident ──→ 04_FormalComplaint
                           │                        │
                           └── [primary incident] ──┘
                                      ↓
                               HR Investigation
```

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | March 2026 | Initial release |

## Technical Notes

- All dates preserved in YYYY-MM-DD format for chronological clarity
- Email headers standardized: From, To, Cc, Sent, Subject fields
- Chat log timestamps maintained in original HH:MM format (24-hour)
- File naming convention: `YYYY-MM-DD_NN_Type_Subject.md`

---

**Codebook maintained internally. For questions about methodology, contact data contributor.**  
**Do not distribute K_MAPPING.key file outside authorized research team.**
