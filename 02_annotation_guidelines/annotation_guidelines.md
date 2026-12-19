# Annotation Guidelines
## Support-Routing Dataset

**Project:** AI Data Annotation and Evaluation  
**Author:** Joshua Oke

### 1. Purpose

These guidelines define how customer-support messages should be classified into four categories: Billing, Delivery, Account and General.

The aim is to ensure that messages are labelled consistently based on the customer's actual intent.

### 2. Label Definitions

| Label | Definition | Example |
|---|---|---|
| Billing | Charges, payments, refunds and payment-related issues. | I was charged twice. |
| Delivery | Parcels, shipments, delivery status and delivery problems. | Where is my parcel? |
| Account | Account access, password resets and profile changes. | Reset my password. |
| General | General product or service information that does not fit the other categories. | What sizes do you sell? |

### 3. General Annotation Rules

1. Read the complete message before assigning a label.
2. Focus on the customer's actual request, not just individual keywords.
3. Select the category that best represents the customer's main intent.
4. Use only the four approved categories.
5. Do not assume information that is not provided.
6. Mark each message source as either Original or Synthetic.
7. Record a short explanation when a decision needs clarification.

### 4. Multiple-Intent Annotation

A message is multi-intent when it contains two or more independent requests that can be handled separately.

Apply these rules:

- Use the first explicit request as the primary label.
- Record another relevant category as the secondary intent.
- Mark Intent Type as Multi.
- If there is only one request, mark Intent Type as Single.
- Do not allow a later request to override the first explicit request.

**Example:**

Message: "Refund my payment and tell me where my parcel is."

- Primary label: Billing
- Secondary intent: Delivery
- Intent type: Multi
- Ambiguous: No

The refund request comes first, so Billing remains the primary label.

### 5. Ambiguity and Edge Cases

A message should be marked ambiguous when its wording does not provide enough information to confidently identify the intended category, or when multiple reasonable interpretations exist.

Important distinctions:

- Multiple requests do not automatically mean a message is ambiguous.
- A message can be Multi without being ambiguous.
- A message can contain background information without that information representing another intent.
- When a decision is difficult, choose the best-supported label and document the reasoning.

The edge-case log should contain:

- Message ID
- Description of the issue
- Selected label
- Explanation of the decision

### 6. Adjudication Decisions

Two disputed annotations were reviewed during the capstone.

**M3 — Password Reset**

Message: "Reset my password."

Final decision: Account.

Reason: Password resets relate to account access. The message contains one clear request, so the original Account annotation was retained.

**M5 — Refund and Parcel Status**

Message: "Refund my payment and tell me where my parcel is."

Final decision:
- Primary: Billing
- Secondary: Delivery
- Intent type: Multi
- Ambiguous: No

Reason: The message contains two independent requests. The refund request appears first, making Billing the primary category.

### 7. Suggested Annotation Fields

Each annotation record should include:

| Field | Description |
|---|---|
| Message ID | Unique identifier for the message |
| Message Text | Complete customer-support message |
| Source | Original or Synthetic |
| Primary Label | Main category |
| Secondary Intent | Additional category, if applicable |
| Intent Type | Single or Multi |
| Ambiguous | Yes or No |
| Reasoning / Notes | Brief explanation where necessary |

### 8. Quality Assurance Checklist

Before completing an annotation batch:

- Confirm that every message has a source label.
- Check that all primary labels belong to the approved categories.
- Verify that multi-intent messages follow the first-request rule.
- Ensure secondary intents are recorded where necessary.
- Check that ambiguous cases have explanations.
- Review similar messages for consistent labelling.
- Confirm that M3 is Account and M5 is Billing with Delivery as secondary.
- Keep synthetic practice messages separate from model evaluation.

### 9. Scope and Data Handling

This project uses a fictional training dataset.

Additional practice messages must be identified as Synthetic. No real customer records or personal information should be introduced.

Model evaluation must use only the eight original messages (M1–M8), not the additional synthetic examples.

---

**End of Guidelines**
