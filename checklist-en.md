# EU AI Act Operational Checklist for SMEs (Regulation (EU) 2024/1689)

Use this checklist to build a clear picture of the AI systems already running inside your company, confirm your legal role under Regulation (EU) 2024/1689, and rank technical and organisational actions before engaging legal counsel or rolling out new integrations.

> **Scope notice:** Technical and organisational self-assessment maintained by [EMPV](https://empv.it/en/ai-act-consulting/). It does not constitute legal advice or a conformity certification.

---

## 1. AI Tool & Shadow AI Inventory

You cannot assess obligations for tools nobody knows are running. Almost every SME uncovers at least three or four unrecorded AI tools once department leads are asked directly.

- [ ] Maintained an internal AI system register (start from [`templates/ai-system-inventory.csv`](templates/ai-system-inventory.csv)) with an explicit owner and review date.
- [ ] Checked with leadership, sales, finance/admin, engineering/operations, HR, and support for personal or free accounts in daily use (ChatGPT, Claude, Copilot, Gemini, call transcribers, image tools).
- [ ] Audited AI features bundled inside existing SaaS subscriptions (CRM, ERP, ATS hiring tools, helpdesk platforms, office suites).
- [ ] Documented for each tool: vendor, business purpose, user group, data categories pasted or connected (personal data, special categories, CAD/technical files, pricing, trade secrets), and processing location (EU region, non-EU cloud, or local/on-premise).

---

## 2. Role Classification (Deployer vs Provider)

Obligations depend on the role you hold for each specific system. One business can be a *deployer* for one tool and a *provider* for another.

- [ ] Marked every system where the organisation acts as a **Deployer** (using a third-party AI system under its authority in a professional activity).
- [ ] Flagged any in-house or commissioned AI system placed on the market or put into service under the company's own name or trademark (**Provider**).
- [ ] Reviewed Art. 25 triggers: have we substantially modified a third-party high-risk AI system, or changed the intended purpose of a general system so it becomes high-risk? If so, assess Provider obligations.
- [ ] Clarified whether distributor or importer duties apply if the company resells third-party software or machinery embedding AI components.

---

## 3. Prohibited Practices Screening (Art. 5 — applicable since 2 February 2025)

Confirm none of the prohibited practices occur internally or through third-party plugins:

- [ ] No emotion recognition systems used in the workplace or educational settings (outside narrow medical or safety exceptions explicitly allowed by the regulation).
- [ ] No social scoring mechanisms generating disproportionate or out-of-context unfavourable treatment.
- [ ] No biometric categorisation inferring sensitive attributes (political opinions, union membership, beliefs) and no untargeted facial scraping from the web or CCTV.
- [ ] No deceptive or subliminal manipulation designed to exploit specific vulnerabilities.

---

## 4. High-Risk System Screening (Annex III & Annex I)

Escalate any use case touching high-risk areas, since deployers also carry specific duties (human oversight by competent staff, log retention where under their control, worker notification, and FRIA where required):

- [ ] **HR & workforce management:** do we use AI to filter CVs, rank applicants, evaluate interviews, allocate tasks based on personal traits, or monitor/evaluate employee performance?
- [ ] **Credit, insurance, or essential services:** does any AI tool contribute to creditworthiness decisions, health/life insurance risk pricing, or access to essential services?
- [ ] **Safety components in regulated products (Annex I):** do we embed AI models in machinery, medical devices, industrial automation, or CE-marked safety components?
- [ ] For any potential high-risk system, have we collected the vendor's AI Act instructions for use and technical limits?
- [ ] If a high-risk AI system is deployed in the workplace, is advance notice to workers and their representatives planned before deployment (Art. 26(7))?

---

## 5. Transparency Duties (Art. 50)

- [ ] External users and staff interacting directly with chatbots or voice agents are clearly informed they are dealing with an automated AI system (unless obvious from context).
- [ ] Synthetic or manipulated audio, images, or video (deepfakes or photorealistic assets) used in marketing or external comms meet applicable labelling and disclosure rules.
- [ ] AI-generated texts published to inform the public on matters of public interest undergo documented human editorial review or carry clear disclosure.

---

## 6. AI Literacy — Art. 4 (in force since 2 February 2025)

Article 4 requires providers and deployers to take measures to ensure a sufficient level of AI literacy for staff and anyone operating or using AI systems on their behalf, taking into account technical knowledge, experience, education, and context of use.

- [ ] Built a role-based training plan (leadership/process owners vs operational staff) instead of a single generic slide deck for everyone.
- [ ] Staff understand concrete model failure modes (hallucinations, fabricated numbers/clauses, bias, prompt confidentiality) and know which outputs require mandatory human verification before reaching customers or entering ERP/CRM records.
- [ ] Sessions, materials, and attendance are logged in a living tracker ([`templates/ai-literacy-tracker.csv`](templates/ai-literacy-tracker.csv)), including onboarding for new hires and updates when new tools are introduced.

---

## 7. Technical Governance, Data Security & GDPR Alignment

The AI Act complements the GDPR rather than replacing it; both need to work together operationally.

- [ ] Written internal AI acceptable-use policy approved and shared with all staff.
- [ ] Business cloud plans (ChatGPT Business/Enterprise, Claude Team/Enterprise, Copilot, API endpoints) have training opt-out / zero-data-retention verified both contractually (DPA) and in admin settings.
- [ ] For confidential IP, technical specs, or restricted datasets, evaluated dedicated EU hosting or [local / on-premise AI](https://empv.it/en/local-ai-for-businesses/) with role-based access control on indexed documents (RAG).
- [ ] Integrations between AI components and ERP/CRM enforce deterministic validation and explicit human approval before binding commitments (orders, quotes, accounting entries, legal communications).
- [ ] Basic operational logs exist (tool, model/version, timestamp, operator, human overrides or failure flags) aligned with retention policies.
- [ ] Lightweight intake rule established so departments clear new AI tools before adopting them, preventing Shadow AI from creeping back in.

---

## Recommended sequence

1. Finish sections 1, 2, and 3 within two weeks so decisions rest on real usage data.
2. Close already-active gaps first (Art. 4 training plan, internal usage policy, cloud training opt-out verification).
3. Schedule technical and documentation upgrades for any high-risk or customer-facing workflows ahead of the 2026–2027 deadlines.

More operational detail: [AI Act consulting and compliance — EMPV](https://empv.it/en/ai-act-consulting/) · [Corporate AI training](https://empv.it/en/corporate-ai-training/).
