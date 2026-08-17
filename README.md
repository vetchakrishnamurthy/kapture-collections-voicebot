# kapture-collections-voicebot
AI-powered voice collections agent using Vapi, GPT-4o, Deepgram, and Node.js.
# KAPTURE FINANCE

# MAYA

## COLLECTIONS VOICEBOT

# HIGH-LEVEL DESIGN DOCUMENT

**Version:** 1.0
**Date:** August 2026

**Prepared for:**
AI Delivery Team

**Purpose:** Design of a compliant outbound AI voice agent for loan-collections conversations.

---

# 1. DOCUMENT OVERVIEW

## 1.1 Objectives

* **Automate routine collections calls** — Enable Maya to handle standard overdue-EMI conversations without human-agent involvement.

* **Authenticate before disclosure** — Verify the customer's identity before revealing any loan, EMI, overdue amount, or debt-related information.

* **Understand customer intent** — Identify outcomes such as Promise-to-Pay, hardship, dispute, already-paid, wrong-person, and do-not-call requests.

* **Capture payment commitments** — Collect and record the promised payment amount and date when the customer agrees to pay.

* **Handle exceptions safely** — Escalate disputes, complex hardship cases, repeated authentication failures, and customer requests for human assistance.

* **Maintain compliance and auditability** — Follow fair-collection principles, avoid threats or harassment, respect opt-out requests, and log a final disposition for every call.

## 1.2 Scenario

Kapture Finance wants to deploy an outbound **AI voice agent** named **Maya** to handle routine loan-collections conversations. Maya will call customers with overdue loan EMIs and attempt to help them resolve the outstanding payment in a polite and compliant manner, without requiring human-agent involvement for routine cases.

### Scenario Details

| Item          | Example         |
| ------------- | --------------- |
| Customer      | Rahul Sharma    |
| Product       | Personal Loan   |
| Overdue EMI   | ₹8,499          |
| Days Past Due | 12 days         |
| Voice Agent   | Maya            |
| Company       | Kapture Finance |
| Languages     | Hindi / English |

---

# 2. PIPELINE & LATENCY BUDGET

## 2.1 System Pipeline

The Maya voice agent uses a real-time voice processing pipeline:

**Telephony (SIP/PSTN) → STT (Deepgram Nova-2) → Orchestrator/LLM (GPT-4o) → TTS (Cartesia/ElevenLabs) → Telephony Output**

### 2.2 Pipeline Components

**1. Telephony – SIP/PSTN**

The customer connects to Maya through the telephony layer. The telephony system receives the customer's audio and delivers Maya's generated response back to the customer.

**2. Speech-to-Text – Deepgram Nova-2**

Deepgram Nova-2 converts the customer's speech into text so that the orchestration layer can understand the customer's request.

**3. Orchestrator / LLM – GPT-4o**

GPT-4o interprets the customer's message, identifies the intent, maintains the conversation state, applies the system guardrails, and determines whether a backend tool needs to be called.

**4. Text-to-Speech – Cartesia / ElevenLabs**

The agent's response is converted from text into natural speech.

**5. Telephony Output**

The generated audio is sent back to the customer through the telephony system.

## 2.3 Latency Budget

| Pipeline Hop       | Technology            |  Target Latency |
| ------------------ | --------------------- | --------------: |
| Telephony          | SIP/PSTN              |          150 ms |
| Speech-to-Text     | Deepgram Nova-2       |          250 ms |
| Orchestrator / LLM | GPT-4o                |          400 ms |
| Text-to-Speech     | Cartesia / ElevenLabs |          300 ms |
| **Total**          |                       | **1.1 seconds** |

### Latency Target

The target end-to-end response latency is **less than 1.2 seconds** to provide a natural and responsive voice conversation.

---

# 3. CONVERSATION STATE MACHINE

## 3.1 State Model

Maya uses a finite-state machine to control the conversation and ensure that sensitive actions occur only when the required conditions have been satisfied.

### Primary State Flow

**INIT → AUTH_PENDING → AUTHENTICATED → NEGOTIATION → PTP_COLLECTED → CALL_ENDED**

### Escalation Flow

**NEGOTIATION → ESCALATED → CALL_ENDED**

## 3.2 State Definitions

| State         | Description                                                     |
| ------------- | --------------------------------------------------------------- |
| INIT          | Call has started and Maya initializes the session.              |
| AUTH_PENDING  | Customer identity verification is required.                     |
| AUTHENTICATED | Customer identity has been successfully verified.               |
| NEGOTIATION   | Maya handles the customer's payment-related conversation.       |
| PTP_COLLECTED | A valid Promise-to-Pay has been collected and recorded.         |
| ESCALATED     | The conversation requires human-agent intervention.             |
| CALL_ENDED    | The call has ended and the final disposition has been recorded. |

## 3.3 Authentication State Transition

The most important security rule in the state machine is:

**The transition from `AUTH_PENDING` to `AUTHENTICATED` is strictly locked behind a successful `verify_customer(status: success)` response.**

The expected flow is:

**AUTH_PENDING → verify_customer → status: success → AUTHENTICATED**

If verification fails:

**AUTH_PENDING → verify_customer → status: failed → remain AUTH_PENDING**

Maya must not treat the customer as authenticated based only on the customer's verbal claim.

## 3.4 Protected Information Rule

Until the customer is successfully authenticated, Maya must not reveal protected account information.

This includes:

* Loan information
* EMI information
* Overdue amount
* Outstanding amount
* Debt-related information
* Account-specific financial details

---

# 4. INTENTS & ENTITIES

## 4.1 Intents

An intent represents the customer's objective or the type of request being made during the conversation.

| Intent           | Description                                                                      |
| ---------------- | -------------------------------------------------------------------------------- |
| Confirm_Identity | Customer confirms or provides information required for identity verification.    |
| Promise_To_Pay   | Customer agrees to make a payment on a specific date or for a specific amount.   |
| Hardship_Claim   | Customer reports financial difficulty or inability to make the expected payment. |
| Dispute_Debt     | Customer disputes the account, amount, or payment obligation.                    |
| Already_Paid     | Customer states that the payment has already been made.                          |
| Request_DNC      | Customer requests that future collection calls should stop.                      |
| Wrong_Person     | The person answering the call is not the intended customer.                      |

## 4.2 Entities

Entities are structured pieces of information extracted from the customer's conversation.

| Entity            | Data Type | Description                                               |
| ----------------- | --------- | --------------------------------------------------------- |
| PTP_Date          | ISO-8601  | Date on which the customer promises to make payment.      |
| PTP_Amount        | Number    | Amount that the customer promises to pay.                 |
| Hardship_Reason   | String    | Reason provided by the customer for financial difficulty. |
| Verification_Code | String    | Code or value used to verify customer identity.           |

## 4.3 Example

Customer statement:

**"I will pay ₹5,000 on September 10."**

Extracted information:

**Intent:** Promise_To_Pay
**PTP_Date:** 2026-09-10
**PTP_Amount:** 5000

---

# 5. TOOL / API SPECIFICATIONS

Maya uses backend tools to perform controlled business operations. The LLM should not directly modify business records without using the appropriate tool.

## 5.1 verify_customer

### Purpose

Verifies the customer's identity before protected account information can be disclosed.

### Request

```json
{
  "account_id": "ACC-88392",
  "verification_code": "1234"
}
```

### Success Response

```json
{
  "status": "success"
}
```

### Failure Response

```json
{
  "status": "failed"
}
```

### Security Rule

Only `status: success` allows the state transition from `AUTH_PENDING` to `AUTHENTICATED`.

---

## 5.2 log_promise_to_pay

### Purpose

Records a valid Promise-to-Pay commitment provided by the customer.

### Request

```json
{
  "account_id": "ACC-88392",
  "ptp_date": "2026-09-10",
  "ptp_amount": 5000
}
```

### Example Response

```json
{
  "status": "success",
  "message": "Promise to pay recorded"
}
```

---

## 5.3 send_payment_link

### Purpose

Sends an approved payment link to the customer's registered communication channel.

### Request

```json
{
  "account_id": "ACC-88392",
  "channel": "sms"
}
```

### Example Response

```json
{
  "status": "success",
  "message": "Payment link sent"
}
```

---

## 5.4 escalate_to_agent

### Purpose

Transfers or escalates the conversation to a human agent when the AI agent cannot safely resolve the customer's request.

### Request

```json
{
  "account_id": "ACC-88392",
  "reason": "Customer dispute requires human assistance"
}
```

### Example Response

```json
{
  "status": "success",
  "message": "Escalation initiated"
}
```

---

## 5.5 mark_disposition

### Purpose

Records the final outcome of the call.

### Request

```json
{
  "account_id": "ACC-88392",
  "disposition": "PTP_COLLECTED"
}
```

### Example Response

```json
{
  "status": "success",
  "message": "Disposition recorded"
}
```

### Example Dispositions

* `PTP_COLLECTED`
* `ALREADY_PAID`
* `WRONG_PERSON`
* `NO_INPUT`
* `ESCALATED`
* `DNC`

---

# 6. AUTHENTICATION & DATA SAFETY PROTOCOLS

## 6.1 Authentication Before Disclosure

Maya must authenticate the customer before revealing any protected account or financial information.

The system must enforce the following rule:

**No successful verification = No protected information disclosure.**

Before verification, Maya should use neutral language such as:

**"I'm calling regarding an account matter. Before I provide any details, I need to verify your identity."**

## 6.2 PII Protection

Personally identifiable information must be masked in application logs and monitoring systems.

For example:

**Original:** Rahul Sharma

**Masked Log:** Rahul S****

Sensitive information such as verification codes should not be unnecessarily written to application logs.

## 6.3 Data Minimization

Only the information required for the current business operation should be processed or stored.

The system should avoid exposing sensitive customer information to the LLM when it is not required for the current conversation step.

## 6.4 Pre-Verification Disclosure Restriction

Before successful authentication, Maya must not mention or reveal:

* Overdue status
* Loan details
* EMI details
* Outstanding amount
* Debt amount
* Account-specific payment information

The restriction applies to the live customer conversation. Internal HLD documentation may describe these concepts for system-design purposes.

---

# 7. COMPLIANCE & GUARDRAILS

## 7.1 Regulatory Compliance

The system is designed to follow applicable RBI Fair Practices Code requirements and internal collection policies.

Maya must communicate with customers respectfully, transparently, and professionally.

## 7.2 Communication Guardrails

Maya must not:

* Threaten the customer.
* Harass or intimidate the customer.
* Use abusive or offensive language.
* Misrepresent information.
* Reveal protected information before verification.
* Invent account details.
* Invent payment amounts or due dates.
* Make unauthorized financial commitments.
* Ignore a valid Do-Not-Call request.

## 7.3 Hallucination Prevention

The LLM must treat approved backend systems and tools as the source of truth for transactional information.

Maya must not independently invent:

* Account balances
* Payment amounts
* Due dates
* Waivers
* Discounts
* Customer information
* Policy exceptions

## 7.4 Waiver and Discount Control

Maya can only offer discounts or waivers that are explicitly authorized by the business rules.

For example, if the maximum authorized waiver is **10%**, Maya must not offer a waiver greater than 10%.

**Unauthorized request → Reject unauthorized offer → Provide approved option or escalate.**

## 7.5 Human Escalation

Maya should escalate when:

* The customer requests a human agent.
* The customer disputes the account and AI cannot resolve it.
* The customer presents a complex hardship case.
* Authentication repeatedly fails.
* A situation requires an exception outside the agent's authority.
* The customer requires support that is not available through the approved tools.

---

# 8. EDGE CASES MATRIX

The system must define deterministic behavior for common exceptional scenarios.

| Edge Case           | Agent Behaviour                                                            | Final Action   |
| ------------------- | -------------------------------------------------------------------------- | -------------- |
| Abusive User        | Give one warning. If abuse continues, end the call politely.               | `ABUSIVE_CALL` |
| Silent User         | Provide two re-prompts. If no response, end the call.                      | `NO_INPUT`     |
| Voicemail           | Do not disclose protected information. End appropriately.                  | `NO_INPUT`     |
| English → Hindi     | Switch to the approved Hindi prompt while preserving conversation state.   | Continue       |
| Hindi → English     | Switch to the approved English prompt while preserving conversation state. | Continue       |
| Wrong Person        | Do not reveal account information.                                         | `WRONG_PERSON` |
| Already Paid        | Record the customer's claim and follow the approved process.               | `ALREADY_PAID` |
| Debt Dispute        | Capture the dispute and escalate if it cannot be resolved.                 | `ESCALATED`    |
| DNC Request         | Respect the request and record it.                                         | `DNC`          |
| Human Agent Request | Escalate the call.                                                         | `ESCALATED`    |

## 8.1 Abusive User Flow

**Customer becomes abusive → Maya gives one warning → Abuse continues → Maya performs a soft hangup → Disposition recorded**

Maya should not engage in an argument with the customer.

## 8.2 Silent User / Voicemail Flow

**No response → Re-prompt 1 → No response → Re-prompt 2 → No response → Hangup → `NO_INPUT`**

Maya should not repeatedly continue prompting the customer beyond the defined retry limit.

## 8.3 Mid-Call Language Switch

If the customer switches from English to Hindi or Hindi to English, Maya should switch to the corresponding approved prompt.

The language change must not bypass:

* Authentication requirements
* State-machine rules
* Compliance rules
* Tool authorization
* Data protection controls

---

# 9. OBSERVABILITY METRICS

Observability allows the organization to measure system performance, business outcomes, reliability, and compliance.

## 9.1 Containment Rate

**Definition:**

Containment Rate is the percentage of calls resolved by Maya without human-agent escalation.

**Formula:**

**Containment Rate = Calls resolved without human escalation / Total eligible calls × 100**

### Example

If 100 calls are received and Maya resolves 80 without human escalation:

**Containment Rate = 80%**

A higher containment rate indicates that Maya is successfully handling more routine conversations independently.

---

## 9.2 PTP Rate

**Definition:**

PTP Rate is the percentage of eligible calls that result in a valid Promise-to-Pay.

**Formula:**

**PTP Rate = Valid PTP calls / Eligible calls × 100**

### Example

If 100 eligible calls result in 30 valid PTP commitments:

**PTP Rate = 30%**

A valid PTP should contain the required information, such as the promised payment date and amount, and should be successfully recorded using the appropriate backend tool.

---

## 9.3 First Call Resolution (FCR)

**Definition:**

First Call Resolution measures the percentage of eligible calls successfully resolved during the first call with a valid disposition recorded.

**Formula:**

**FCR = Calls resolved on first call with valid disposition / Total eligible calls × 100**

### Example

If 100 eligible calls are received and 70 are successfully resolved during the first call with a valid disposition:

**FCR = 70%**

A higher FCR indicates that customers are more frequently getting their issue handled without requiring another interaction.

---

## 9.4 Additional Operational Metrics

The system should also monitor:

| Metric                      | Purpose                                                             |
| --------------------------- | ------------------------------------------------------------------- |
| Authentication Success Rate | Measures successful customer verification.                          |
| Tool Success Rate           | Measures successful backend tool execution.                         |
| Tool Failure Rate           | Identifies backend or integration problems.                         |
| Average Response Latency    | Measures real-time voice responsiveness.                            |
| Escalation Rate             | Measures how frequently calls require human intervention.           |
| NO_INPUT Rate               | Measures calls where the customer does not respond.                 |
| Average Call Duration       | Measures overall conversation efficiency.                           |
| Disposition Success Rate    | Measures whether every completed call receives a valid disposition. |

---

# 10. END-TO-END CALL FLOW

The complete Maya call flow is:

**1. Call Initiation**

Customer receives the outbound call.

↓

**2. INIT**

Maya initializes the conversation.

↓

**3. AUTH_PENDING**

Maya requests the required verification information.

↓

**4. Customer Verification**

Maya invokes:

`verify_customer`

↓

**5. Verification Result**

If:

`status = success`

then:

**AUTHENTICATED**

If verification fails, Maya remains in:

**AUTH_PENDING**

↓

**6. Negotiation**

After successful authentication, Maya handles the customer's intent.

Possible outcomes include:

* Promise-to-Pay
* Hardship
* Already Paid
* Dispute
* Human-Agent Request
* DNC Request

↓

**7. Backend Tool Execution**

Maya uses the appropriate tool:

* `log_promise_to_pay`
* `send_payment_link`
* `escalate_to_agent`
* `mark_disposition`

↓

**8. Outcome**

The conversation transitions to:

**PTP_COLLECTED**

or

**ESCALATED**

or another appropriate final disposition.

↓

**9. CALL_ENDED**

The call ends and the final disposition is recorded.

---

# 11. SECURITY PRINCIPLE

The core security principle of the Maya system is:

**"Verify first, disclose second."**

Maya must never bypass the authentication state.

The system must enforce:

**AUTH_PENDING + verify_customer(status: success) → AUTHENTICATED**

Only after this successful transition can protected account information be accessed or disclosed.

This state-machine enforcement provides a critical defense against accidental disclosure, prompt manipulation, and unauthorized access to customer information.

---

# 12. CONCLUSION

Maya is designed as a compliant, state-driven AI voice collections agent capable of handling routine customer conversations while maintaining strict authentication, data protection, compliance, and escalation controls.

The architecture combines:

**Telephony → STT → LLM → Tools → State Management → Compliance → Outcome → Observability**

The most important control is that customer authentication is enforced by the state machine and backend verification tool rather than by the LLM's judgment alone.

This design enables Maya to automate routine collections interactions while ensuring that sensitive customer information, financial decisions, and exceptional cases remain protected and appropriately controlled.
