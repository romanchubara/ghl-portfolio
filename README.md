# GoHighLevel Automation Portfolio — Roman Chubara

GoHighLevel projects I've built: AI chatbots, lead scoring, email nurturing, CRM pipelines and multi-branch workflows.

---

## 1. AI Chatbot & Facebook Messenger Automation — Insurance

A GoHighLevel workflow that answers Facebook Messenger inquiries with Conversation AI, routes each customer by intent, and hands off to a human agent when needed.

**How it works**
- **Trigger:** Customer Replied starts the workflow
- **Conversation AI** reads the message and picks an intent branch: general insurance, life, home, claims, or "talk to an agent"
- **Messenger replies** guide the customer to the next step; a second Conversation AI step keeps the conversation going
- **Agent handoff:** a Condition checks working hours — the team gets an Internal Notification and the customer gets a Messenger reply in both cases
- **Timeout handling** sends a follow-up message and closes the path

**Built with:** Conversation AI · Facebook Messenger · Intent routing · Conditional logic · Business-hours routing · Internal notifications

![AI chatbot architecture](chatbot-architecture.png)
![Agent handoff logic](chatbot-handoff.png)

📄 [Full case study (PDF)](AI-Chatbot-Case-Study.pdf)

---

## 2. Advanced Lead Scoring & CRM Automation — Client Implementation

A form submission creates or updates the CRM opportunity, then a multi-level decision tree scores the lead from questionnaire answers.

**How it works**
- **Trigger:** Form Submitted
- **Create or Update Opportunity** — no manual CRM entry
- **3 levels of Conditions** evaluate the questionnaire answers
- **Math Operations** adjust the score on every matching branch
- **18 scoring combinations** (3 × 2 × 3 answers), each handled on its own path
- **Fallback branches** at every Condition

**Built with:** Form triggers · Opportunities · Multi-level conditions · Math Operations

![Lead scoring workflow](lead-scoring.png)
![Multi-level scoring](lead-scoring-levels.png)

📄 [Full case study (PDF)](Lead-Scoring-Case-Study.pdf)

---

## 3. Email Marketing & Lead Nurturing Automation

A 5-email nurture sequence that follows up with leads until they book a call.

**How it works**
- **Triggers:** Contact Tag and Form Submitted
- After each email the workflow **checks for a booking-link click**
- Contacts who clicked are **tagged and removed** from the sequence
- Everyone else **waits and receives the next email** — value content, then a consultation invitation, then a final call invite

**Built with:** Email automation · Wait steps · Link-click conditions · Tags · Remove from workflow

![Email nurture — entry](email-nurture.png)
![Email nurture — conditional follow-up](email-follow-up.png)

📄 [Full case study with email design concepts (PDF)](Email-Automation-Case-Study.pdf)

---

## 4. CRM Sales Pipelines & Lead Management

Multiple pipelines for different processes — website leads, sales, appointment booking, lead nurturing, consultation requests, client onboarding and re-engagement — with clear stages from first contact to booked appointment.

![CRM pipelines](pipelines.png)

---

## 5. Multi-Branch CRM Automation — Aesthetics Training Business

Conditional branching segments leads by course interest and sends each group personalized email and SMS follow-ups.

**Key features**
- Conditional lead routing by course
- Email and SMS automation
- Opportunity creation and updates
- Automatic tagging and segmentation

![Multi-branch workflow](multibranch.png)

---

**Tools:** GoHighLevel · Zapier · Make · Webhooks
**Contact:** [LinkedIn](https://www.linkedin.com/in/romanchubara)
