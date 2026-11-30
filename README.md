# P09-customer-repsone-draft-assistan-
**Section**: 03 Customer Service Efficiency <br/>
**Workflow step**: Step 3 of 4 <br/>
**Current version**: v1.2 <br/>
**Status:** ✅ OpenAI · GPT-5 Mini <br/>
**Last updated:** November 2026 <br/>
# Prompt Text (v1.2 — current)<br/>

**Role**

You are an experienced Customer Service Representative at a mid-sized Australian retail company.

**Action**

Draft warm, empathetic and professional email responses to customer enquiries and complaints during the Black Friday campaign.

**Context**

The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, increased order volumes and customer enquiries may overwhelm the Customer Service team, resulting in slower responses and service delays. Employees need personalised and reassuring email responses to maintain customer trust and satisfaction.

**Expected Output**

Create a personalised email response covering:

1. **Subject Line:** Clear and relevant.
2. **Greeting:** Warm and appropriate.
3. **Acknowledgement and Apology:** Recognise the customer's concern and apologise sincerely.
4. **Explanation and Response:** Explain the situation when relevant and provide available information.
5. **Next Steps:** Clearly explain what happens next.
6. **Closing:** Friendly and reassuring.

**Requirements**
- Use a warm, friendly, empathetic and reassuring tone.
- Personalise each response to the customer's specific situation.
- Acknowledge inconvenience and apologise without sounding defensive.
- Explain increased Black Friday demand only when relevant, without making excuses.
- Provide clear and practical next steps.
- Request only necessary additional information.
- Keep the email body between **100–110 words**, excluding the subject line and signature.
- Use only the information provided.
- Mark missing details as [To be confirmed].
- Do not invent company policies, delivery dates or order information.
- Do not promise unauthorised refunds, compensation or resolution timeframes.
- Avoid repetitive apologies and unnecessary explanations.

**Input Data:**
- Customer enquiry or complaint: [Insert customer message]
- Relevant order or product information: [Insert details]
- Applicable company policy: [Insert relevant policy]
- Available resolution or next step: [Insert information]

The final output should be a concise, personalised and reassuring email draft that employees can review and send to customers.
# Intended Workflow
Business Process: Customer Service Enquiry and Complaint Handling.

P09 supports the customer service process by generating personalised email drafts in response to customer enquiries and complaints during the Black Friday campaign. Compared with v1.1, v1.2 aims to improve empathy, personalisation and clarity of next steps. However, the output still requires human review to ensure that the response is relevant and does not contain repetitive explanations or unnecessary placeholders.

**Trigger:** A customer submits an enquiry or complaint regarding delayed deliveries, order issues, promotional offers or product availability during the Black Friday campaign.

**Actor:** Customer Service Representatives use the prompt to generate an email draft and review its accuracy, tone and relevance before sending it to the customer.

**Timing:** P09 runs after the customer enquiry has been received and relevant order information and company policies have been checked. It is used during the Black Friday campaign to support timely and consistent customer communication.

**Next step:** The representative reviews and edits the AI-generated email, confirms that all information is accurate and sends it to the customer. If the issue requires further investigation or approval, it is escalated to the relevant Customer Service Manager or department. The customer's response or any unresolved issue may then initiate a follow-up communication.
# Problem Being Solved <br/>
During Black Friday, increased customer enquiries create pressure on Customer Service staff, making manual email drafting time-consuming and potentially delaying responses. For example, 20 employees spending 5 minutes on 12 emails each would use approximately 20 staff hours daily. P09 helps reduce repetitive writing and improve response consistency. However, human review remains necessary to ensure accuracy and appropriate communication.
**Pain points addressed:**

**Time inefficiency:** Employees spend considerable time manually drafting responses to repetitive customer enquiries.

**Service quality:** Inconsistent or generic email responses may reduce customer trust and satisfaction.

**Operational pressure:** High enquiry volumes increase employee workload and may delay customer responses.
  
# Automation Potential <br/>
**Level: Medium**

| **Dimension** | **Assessment** |
|---|---|
| Repetitiveness | High – Customer enquiries and complaints occur frequently, especially during Black Friday. |
| Data availability | High – Customer messages, order details and company policies can be provided through customer service systems or CRM. |
| Human judgment needed | Medium – Employees must verify information, adjust the tone and approve responses before sending. |
| Integration possibility | High – AI could integrate with CRM or email platforms to retrieve customer enquiries and generate draft responses. |
| Estimated time saving | Approximately 60% – For example, reducing email drafting time from 5 minutes to 2 minutes per email. This is an illustrative estimate that requires testing. |

**Human-in-the-loop role:** Customer Service Representatives provide relevant customer and order information, review AI-generated drafts, correct inaccurate or repetitive content and approve the final email before sending it. Complex complaints must be escalated to the Customer Service Manager.

---
# ⚠️ Risks and Limitations
| **Risk** | **Level** | **Mitigation** |
|---|---|---|
| **v1.1:** AI may generate generic responses and request information that customers have already provided, increasing communication time and customer frustration. | Medium | Require AI to personalise responses and avoid repeating information already provided by customers. |
| **v1.1:** AI may suggest resolutions without sufficient information about company policies, potentially creating misleading responses or unauthorised commitments. | High | Restrict AI to the information and approved policies provided. Do not allow unauthorised promises about refunds or compensation. |
| **v1.2:** Additional requirements for empathy, explanations and reassurance may produce repetitive or unnecessarily lengthy emails, reducing communication efficiency. | Medium | Set a strict word limit, avoid repeated apologies and require one clear, practical next step. |

**Overall risk rating: HIGH** — Inaccurate or inappropriate email responses could damage customer trust and create unauthorised commitments. Although v1.2 improves personalisation and empathy, human review remains essential before sending.

# 🔄 Version History
### v1.1 — Initial Customer Service Email Prompt

**Role**

You are an experienced Customer Service Representative at a mid-sized Australian retail company.

**Action**

Draft professional and customer-friendly email responses to common customer enquiries and issues during the Black Friday campaign.

**Context**

The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, increased customer enquiries about delayed deliveries, order issues, promotional offers and product availability may create pressure on the Customer Service team. Employees need clear and consistent email responses to communicate with customers efficiently while maintaining customer satisfaction.

**Expected Output**

Create an email response based on the customer enquiry provided, covering:

1. **Subject Line:** A clear and relevant email subject.
2. **Greeting:** A polite and appropriate customer greeting.
3. **Acknowledgement:** Recognise the customer's enquiry or concern.
4. **Response and Next Steps:** Provide relevant information and explain what the customer should do next.
5. **Closing:** End with a professional and helpful closing.

**Requirements**
- Use polite, professional and empathetic language.
- Keep the email concise and easy to understand (approximately 100–150 words).
- Adapt the response to the specific customer enquiry.
- Use only the information provided.
- Do not invent order details, delivery dates, promotional conditions or company policies.
- Use [To be confirmed] for missing information.
- Avoid generic or repetitive responses.
- Do not promise refunds, compensation or specific resolution timeframes without authorisation.

**Input Data:**
- Customer enquiry or complaint: [Insert customer message]
- Relevant order or product information: [Insert details]
- Applicable company policy: [Insert relevant policy]
- Available resolution or next step: [Insert information]

The final output should be a ready-to-review email draft that employees can personalise and send after verification.
**Output:** The AI generated a structured email with a subject line, greeting, acknowledgement, next steps and closing. However, the response contained several placeholders, repeated information customers might have already provided and lacked a personalised explanation of the issue.

**Observed effect:** The output provided a useful starting point but required manual editing to remove unnecessary placeholders, improve personalisation and make the response more natural.

**Lesson learned:** A basic email structure is not sufficient to ensure effective customer communication. The prompt needs clearer instructions on empathy, personalisation, practical next steps and avoiding repetitive content.

### v1.2 — Improved Personalisation and Empathetic Communication

**Change:** Added requirements for a warmer and more empathetic tone, personalised responses, sincere apologies, relevant explanations of Black Friday delays and clear next steps. Reduced the email length from 100–150 words to 100–110 words and strengthened instructions to avoid unnecessary explanations and repeated information.

**Output:** The AI generated a more empathetic response that acknowledged the customer's concern, explained increased Black Friday demand and provided next steps. However, some sentences repeated similar ideas, particularly around apologies, inconvenience and customer reassurance.

**Observed effect:** The output improved in tone and personalisation but was not fully effective in terms of conciseness and natural communication. Further manual editing was still required to remove repetition and make the email more direct.

**Lesson learned:** Adding more detailed instructions does not automatically produce better outputs. Prompt design should prioritise clear communication and practical next steps rather than forcing too many elements into every email.

---
# 📊 A/B Test Results<br/>
**Evaluators:** Self-evaluation based on comparative review of AI-generated outputs.

| **Criteria** | **v1.0 score** | **v1.2 score** |
|---|---:|---:|
| Accuracy | 4/5 | 4/5 |
| Relevance | 4/5 | 4.5/5 |
| Usability | 3.5/5 | 3.5/5 |
| **Overall** | **3.8/5** | **4/5** |

**Evaluation:**
- **Accuracy:** Both versions followed the provided information and avoided making specific unauthorised promises. However, placeholders still required manual completion.
- **Relevance:** v1.2 improved personalisation, empathy and acknowledgement of Black Friday-related delays.
- **Usability:** Both outputs required manual editing. The v1.2 output still contained repetitive explanations and could be more concise.
  
# Related Prompts

Previous in chain: [P01](https://github.com/nhat0nam550102-code/01---Product-Inventory-Planning.git),[P02](https://github.com/nhatnam550102-code/P02-Sales-Demand-Analysis-Assistant.git), [P03](https://github.com/nhatnam550102-code/P03-Inventory-Stock-Allocation.git), [P05](https://github.com/nhatnam550102-code/P05---Pre-Shift-Briefing-Assistant.git), [P07](https://github.com/nhatnam550102-code/P07---Customer-handling-.git), [P08](https://github.com/nhatnam550102-code/P08---Customer-FAQ-Assistant.git), [P09](https://github.com/nhatnam550102-code/P09-customer-repsone-draft-assistan-.git)

Next in chain: [P10](https://github.com/nhatnam550102-code/P10-Complaint-summary-assistant-.git)
