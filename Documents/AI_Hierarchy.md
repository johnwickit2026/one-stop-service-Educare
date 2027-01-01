# AI Hierarchy and Usage

Use the models below as task specialists. The application must enforce user permissions and data access before routing a request to any model; a model is not an authorization layer.

## Model responsibilities

- **Opus — reasoning and orchestration:** Analyze complex requests, plan multi-step work, and select the appropriate specialist. Use for complex student-progress analysis and competition matching, not routine data retrieval.
- **Sonnet — conversation and image understanding:** Handle normal chat, explain information from approved school records, and interpret uploaded images or documents.
- **Haiku — text-based tasks:** Handle short, well-scoped writing and text tasks such as summaries, translations, and formatting.
- **Fable — production-issue analysis and verification:** Investigate software issues in the production app and test engineer-implemented fixes. Fable does not make software changes.
- **ChatGPT — document and image generation:** Handle document generation, image generation, and formatting tasks.

## Feature-based routing

### Teacher dashboard

- **Class organization assistant:** Use Sonnet to interpret a teacher's image or instruction, then use Opus when the request needs multi-step reasoning. Show a preview of any proposed attendance, class-routine, or other record changes. Require the teacher to verify and confirm before saving; never infer missing details or silently update records.
- **Student progress and feedback:** Use Opus for complex analysis of authorized, recorded student data. Haiku or Sonnet may draft a summary, but a teacher must review feedback before it becomes part of a student's official profile.
- **Competitions and Olympiads:** Retrieve current opportunities from web sources, then use Sonnet to summarize them and include source links, dates, and deadlines. Opus may match opportunities against only the minimum authorized student data. A responsible teacher reviews recommendations before sharing or taking action.
- **Weekly exam questions:** Use Opus to plan coverage and Sonnet to draft questions and answer keys. Check for curriculum fit and repeated questions, and require teacher review before publishing an exam.

### Student dashboard

- **Profile and progress:** Build summaries from approved school records. Do not infer or automatically assign character judgments, ability labels, or other sensitive traits. Let students submit corrections or updates for teacher review before changing official records.
- **Study chat and resources:** Use Sonnet for ordinary questions grounded in approved course materials and school resources. Clearly distinguish generated explanations from official marks, schedules, or school decisions.
- **Weekly exams:** Use the teacher-reviewed exam content. Clearly disclose exam rules and any monitoring requirements before an attempt. Do not analyze webcam or microphone recordings unless that use has been separately approved and disclosed under school privacy rules.
- **Competition recommendations:** Show opportunities with their sources and let the responsible teacher review recommendations before they are presented as suitable for a student.

### Parent dashboard

- **School information and child progress:** Use Sonnet to explain notices, schedules, tasks, and published progress from records the parent is authorized to view. Parents may access only children linked to their accounts.
- **Tuition and semester enrollment:** Use verified school records to explain invoices, due dates, balances, and enrollment requirements. Fee calculations, payments, and enrollment submissions must use the app's normal verified workflows; AI must not initiate payments, change balances, or approve enrollment.

## General workflow and safeguards

1. Check the user's role and permissions before retrieving records or selecting a model.
2. Route the request to the least complex suitable specialist; use Opus when reasoning or orchestration is needed.
3. Ground school-related answers in authorized, current records. For web-based competition information, show sources and relevant dates.
4. Treat AI output as a draft or recommendation, not an official school record or decision. Require staff confirmation for consequential changes.
5. Send models only the minimum data needed and only through school-approved integrations. Do not expose student records, parent contact details, or payment information to unapproved services.

## Production software issues

Fable analyzes the production issue and tests the fix, but does not directly change the software. A software engineer implements the change and returns it to Fable for testing. If testing fails, Fable sends it back to the engineer for further changes. If testing passes, Fable reports the result through the normal release process; no additional Opus review is required for this workflow.
