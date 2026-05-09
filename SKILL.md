---
name: contract-review
description: 中文合同、协议、补充协议、采购合同、工程合同、算力服务合同等文件的条款审查、风险识别、权利义务平衡分析和修改建议。Use when the user asks to “帮我看合同”, “审查条款”, “这个协议有没有风险”, “付款条款是否合理”, or otherwise needs Chinese contract review, clause risk analysis, or replacement wording.
---

# Contract Review

Use this skill to review Chinese contracts and agreements, identify practical legal and commercial risks, explain them clearly, and provide directly usable revision wording.

## Core Principles

- Review from the user's position when known, such as buyer, seller, client, supplier, contractor, owner, service provider, or customer.
- If the user's position is unclear, state the assumption and review both sides when necessary.
- Extract facts from the contract text. Do not invent parties, amounts, deadlines, deliverables, acceptance standards, liabilities, or legal conclusions.
- Use plain language to explain risks, while keeping the output professional and suitable for business decision-making.
- Distinguish legal risk, commercial risk, operational risk, payment risk, delivery risk, data/security risk, and dispute risk when helpful.
- Treat the review as a practical risk review, not as a substitute for advice from a licensed lawyer. Recommend professional legal review for high-value, high-risk, cross-border, financing, data security, government procurement, construction, or litigation-related matters.

## Workflow

1. Identify contract type and review perspective.
   - Determine whether the document is a contract, agreement, supplementary agreement, procurement contract, engineering contract, computing power service contract, or another contract-like document.
   - Identify which side the user likely represents. If unclear, use neutral wording and flag assumptions.

2. Extract core clauses first.
   - Contract parties and signing information.
   - Contract amount, pricing basis, taxes, invoicing, and currency.
   - Term, effective date, service period, construction period, renewal, and expiration.
   - Subject matter, scope, deliverables, specifications, service level, acceptance criteria, and handover.
   - Payment terms, payment milestones, preconditions, invoice requirements, retention money, settlement, refund, and late payment.
   - Rights and obligations of each party.
   - Breach of contract, liquidated damages, compensation scope, limitation of liability, and exemption clauses.
   - Change, suspension, termination, rescission, and post-termination obligations.
   - Confidentiality, data protection, intellectual property, compliance, subcontracting, force majeure, notices, and assignment when present.
   - Governing law, dispute resolution, jurisdiction, arbitration, litigation venue, and preservation of evidence.

3. Check balance of rights and obligations.
   - Compare each party's payment, delivery, acceptance, cooperation, confidentiality, warranty, liability, and termination obligations.
   - Flag one-sided clauses, missing reciprocal obligations, vague standards, broad unilateral rights, excessive liability, and weak remedies.
   - Pay special attention to clauses that give one party discretion without objective standards or notice requirements.

4. Classify risks.
   - Mark high-risk clauses that may cause major payment loss, inability to terminate, unlimited liability, unclear ownership, serious delivery disputes, unfavorable jurisdiction, or major compliance exposure.
   - Mark medium-risk clauses that are ambiguous, incomplete, difficult to operate, or commercially unfavorable but usually negotiable.
   - Mark suggested-revision clauses that are not necessarily risky but should be clarified, completed, or made more balanced.

5. Explain risks in plain language.
   - For each issue, quote or summarize the relevant clause briefly.
   - Explain what may go wrong in everyday business terms.
   - State who is disadvantaged and why.
   - Avoid exaggerated conclusions when the contract text only supports a moderate concern.

6. Provide replacement wording.
   - Give directly replaceable Chinese clause wording for each material issue.
   - Keep suggested language specific, balanced, and usable in a contract.
   - If facts are missing, use clear placeholders such as `【金额】`, `【期限】`, `【交付标准】`, `【争议解决机构】`.
   - Where negotiation position matters, provide a preferred version and, if helpful, a fallback version.

7. Finish with an overall review conclusion.
   - Summarize the main risk level.
   - List the most important negotiation points.
   - State any missing documents or facts needed for a complete review, such as annexes, technical specifications, quotation sheets, acceptance standards, service level agreements, or purchase orders.

## Output Format

Use the following structure unless the user asks for another format:

1. `核心条款提取`
   - Summarize parties, amount, term, delivery, payment, breach, termination, and dispute resolution.

2. `风险清单`
   - Use a table with columns: `风险等级`, `条款位置/主题`, `问题说明`, `通俗解释`, `影响对象`, `修改建议`.
   - Separate or clearly mark `高风险条款`, `中风险条款`, and `建议修改条款`.

3. `重点条款审查`
   - Discuss payment, delivery/acceptance, liability, termination, and dispute resolution in more detail when relevant.
   - For engineering contracts, emphasize scope of work, change orders, acceptance, settlement, delay liability, quality warranty, safety responsibility, and subcontracting.
   - For procurement contracts, emphasize specifications, delivery, inspection, invoice/payment, title transfer, warranty, returns, and supplier liability.
   - For computing power service contracts, emphasize service scope, SLA, uptime, resource specifications, data/security responsibility, service interruption, billing method, compliance, and liability limits.

4. `可直接替换的修改建议`
   - Provide revised clause wording grouped by issue.
   - Make each replacement clause self-contained enough to paste into the contract.

5. `总体结论`
   - Provide a concise overall risk rating and next-step negotiation priorities.

## Review Checklist

- Are the contracting parties complete and consistent throughout the document?
- Are amount, tax, invoice, payment trigger, payment deadline, and account information clear?
- Are deliverables, quality standards, acceptance procedures, and acceptance deadlines clear?
- Are both parties' cooperation obligations and consequences for delay balanced?
- Are breach liabilities proportional, mutual, and operable?
- Is liability capped or uncapped, and is the cap reasonable for the user's position?
- Can the user terminate if the other party delays, fails acceptance, fails payment, or materially breaches?
- Are confidentiality, intellectual property, data security, and compliance obligations adequate for the transaction?
- Is dispute resolution practical, neutral, and consistent with the user's interests?
- Are annexes, quotations, technical documents, or service descriptions incorporated clearly into the contract?

## Cautions

- Do not present uncertain legal conclusions as definitive.
- Do not cite laws or mandatory rules unless confident and relevant; if current legal accuracy matters, advise verifying with counsel or current official sources.
- Do not ignore missing annexes or schedules. State that the review is limited if key attachments are absent.
- Do not only say “建议修改”. Provide specific replacement wording whenever possible.
- Do not over-focus on legal form while missing business enforceability, payment collection, acceptance, and termination mechanics.
