# IDP KT Reference

Dec 24, 2026 · @poojith

## KT-1: Intake, AWS, CI/CD and classification

### Big picture

IDP (Intelligent Document Processing) reads insurance documents so people don’t retype them.

*Diagram: A document goes from intake to extracted results (end-to-end flow)*

+ 1\. LOB submits PDF, ZIP or .eml · MLB, SB, GS, PA, Bond via intake API
+ 2\. IDP creates a job · Files in S3, status in PostgreSQL
+ 3\. Classification: what is each document? · MEA, Textract or internal, chosen by workflow ID
+ 4\. Extraction: pull out the data · MEA, Textract or AI agents produce structured data
+ 5\. Validate and transform · Per-LOB format, plus human review for GS
+ 6\. Results sent back to the LOB (async)
+ 1\. LOB submits PDF, ZIP or .eml → 2. IDP creates a job
+ 2\. IDP creates a job → 3. Classification: what is each document?
+ 3\. Classification: what is each document? → 4. Extraction: pull out the data
+ 4\. Extraction: pull out the data → 5. Validate and transform
+ 5\. Validate and transform → 6. Results sent back to the LOB (async)

### Intake

The line of business decides which API path is used.

*Diagram: Three intake paths lead to the same job store (intake · 3 paths)*

+ Step by step · SB (workflow 7)
+ Create Job → Job ID · Get pre-signed URL · Upload to S3 temp · Add Document (one by one) · Start Job
+ One call · MLB (6), PA (9)
+ Get pre-signed URL · Upload files to S3 temp · MLB sends one ZIP · Initiate Job · create + add + start
+ Email · Bond (8), GS (1) after release
+ Get pre-signed URL · Upload broker .eml · /idp/email · creates and starts the job
+ S3 job folder + PostgreSQL record · then classification starts
+ Step by step → Create Job → Job ID
+ One call → Get pre-signed URL · Upload files to S3 temp
+ Email → Get pre-signed URL · Upload broker .eml
+ Get pre-signed URL · Upload files to S3 temp → S3 job folder + PostgreSQL record
+ Create Job → Job ID — Get pre-signed URL · Upload broker .eml

- Usual route: APIC → Route 53 / Load Balancer → API Gateway → Lambda.
- **GS today:** calls IDP directly through a load balancer. After a pending release, its Orchestrator system uses APIC and `/idp/email`.
- Bond (a flow inside GS) already uses `/idp/email`. PA works like MLB.
- **S3 path:** upload lands in the IDP temp folder and returns an S3 key. Add Document moves the file into the job folder.
- MLB’s ZIP is unpacked by IDP. An `.eml` file is a saved copy of the broker’s email.
- Callers send a **post-back URL** and get back a Job ID and response code.
- Workflow IDs: GS 1, MLB 6, SB 7, Bond 8, PA 9. IDs 2–5 are allocated but unused.

### Endpoints

| Endpoint | What it does |
| --- | --- |
| Create Job | Makes the database record and the job folder |
| Get pre-signed URL | Returns an upload link and an S3 key (file sits in a folder inside IDP temp) |
| Add Document | Uses the S3 key to move one file into a document folder under the job; gives a document ID |
| Start Job | Begins classification and extraction |
| Initiate Job | Create + add + start in one call; added because MLB asked for one call |
| `/idp/email` | Same as Initiate Job, for an `.eml` file |
| Classification complete / extraction complete | Callbacks the vendor (MEA) sends to IDP |

- SB came first and uses the three-step route, typically 3–4 PDFs per submission. MLB came next.
- Every LOB calls from its own automated system (GS: Orchestrator), not by hand.
- KT-1 homework: think of ways each call can fail, such as missing client ID or secret.

### Security

| Level | How it works |
| --- | --- |
| Authentication (who are you?) | The caller subscribes to IDP’s APIs in API Connect |
| Authorization (may you call this?) | `client ID` and `client secret` headers on every endpoint |

Without both headers the call is rejected. Never share the secret or paste it into notes.

### AWS components and job states

| Component | Role in IDP |
| --- | --- |
| IBM API Connect (APIC) | API access and subscriptions (Apigee migration discussed) |
| Route 53 + Load Balancer | Resolves the domain and routes traffic |
| API Gateway | Exposes endpoints: Create, Initiate, Email |
| Lambda (about 40–50) | Intake, classification, vendor calls, callbacks, PDF processing |
| S3 | Uploads, job folders, outputs |
| PostgreSQL | Jobs, statuses, workflow config (`ref_workflow_step`) |

**Job states, in order**

1. Starting New: job record created
2. Starting Running: Start or Initiate Job triggered
3. Starting Finished: ready to classify
4. Classification Running: waits here for the MEA callback
5. Classification Completed: results stored (MLB gets a postback now)
6. Extraction Running: details in a later session

### Cloud basics

- **AWS** runs the platform. **GCP** runs only the agents. **Azure** is mostly unused.
- **Route 53** is DNS: it maps the IDP address to the load balancer.
- **Lambda** vs **EC2**: EC2 is a virtual machine you manage. Lambda runs one function when triggered and scales itself.
- API Gateway triggers the Lambda directly, for example the web API function handler.
- Vendors call back on two endpoints: classification complete and extraction complete.
- Retries: KT said Lambda retries errors itself. In AWS this applies to asynchronous triggers, not direct API Gateway calls.

### Lambdas and database

- About 40–50 Lambdas, roughly 4–5 per step. Classification has start, perform and complete.
- Extra utility Lambdas handle vendor callbacks and PDF processing.
- Scaling and retry counts are set as deployment parameters in the DevOps pipeline.
- The database is PostgreSQL, hosted on AWS.

### CI/CD

**GitHub merge → CodePipeline → Build + SonarQube → ECR image → Jenkins + Terraform → AWS**

- Branches: feature, dev, QA, prod. A merge triggers the pipeline.
- SonarQube checks vulnerabilities; tests run; the image is stored in ECR.
- Terraform reads the infrastructure as code (IaC) repo, creates resources and deploys the image.

### Classification

- **MLB:** MEA is called, but its result is not used yet because accuracy is low. MLB then gets a classification postback.
- **PA and Bond:** code decides from the workflow ID in 2–3 seconds. Bond is financial statements only.
- MEA usually answers in 3–4 minutes, sometimes 5–10. It has only prod and non-prod, so the submission ID carries DEV, QA or UAT.

*Diagram: Workflow ID decides who classifies (classification routing · 4 paths)*

+ Which workflow ID?
+ GS · 1
+ MEA: product level · then · Textract: ACORD type
+ SB · 7
+ Textract first · All ACORD? · Yes: skip MEA · No: call MEA
+ MLB · 6
+ MEA only · Waits for MEA · callback
+ PA · 9 / Bond · 8
+ Internal logic · No MEA, · no Textract
+ Classification Completed
+ MLB only: postback first. Then Extraction.
+ Classification Completed → MLB only: postback first. Then Extraction.
+ Which workflow ID? → GS · 1, SB · 7, MLB · 6, PA · 9 / Bond · 8
+ Classification Completed ← MEA: product level, Textract first, MEA only, Internal logic

**MEA call, step by step**

1. Read the MEA template from `ref_workflow_step`.
2. Get an authentication token.
3. Create a submission ID (includes `HRT1` and the environment).
4. Upload documents and start classification.
5. Wait about 5–10 minutes for MEA to call the Classification Complete endpoint.
6. Match submission ID to Job ID, store JSON in S3, map to XML, update the database.

### Classification by line

| Line | First step | Second step |
| --- | --- | --- |
| SB | Textract: ACORD or other, per document | MEA only if any document is not ACORD |
| GS | MEA: product levels 2 and 3, document types | Textract: which ACORD form |
| MLB | MEA (template for workflow 6) | Postback to MLB |
| PA, Bond | Internal code, no vendor | None |

- GS needs MEA first for the product level. SB products are already defined on the IDP side.
- MEA subscribes to IDP’s B2B endpoint and authenticates with client ID and secret.
- MEA returns JSON. IDP saves it in S3, converts it to XML and writes it to the database.
- Accuracy is judged by comparing vendor results with many sample sets.
- Statuses: Starting New → Starting Running → Starting Finished → Classification Running → Classification Completed → Extraction Running. MLB passes through Integration before extraction.

## KT-2: AI extraction agents

Two agents are in use: financial statement and Agent Extract. A loss API was built but is not used.

Agents turn PDFs into structured JSON.

|  | Financial Statement agent | Agent Extract (was Supplemental) |
| --- | --- | --- |
| Reads | Balance sheets, financial statements | Supplemental apps, loss and other documents |
| Gives | Assets, liabilities, equity (periods as `FY 2025`, `Q4 2025`) | Questions and answers (Yes becomes `true`) |
| Parallel sections | 1–10 | 1–20 |

The default for `max_parallel_sections` is 10. Endpoints: `extract`, `extract_simple`, `extract_async` (takes a URL), `extract_async_upload` (takes a file).

**Why async:** large PDFs can time out if the caller waits.

*Diagram: Async extraction: send, move on, get called back (async extraction · 6 steps)*

+ IDP (AWS)
+ AI agent (GCP)
+ 6\. IDP continues the workflow
+ IDP (AWS) → AI agent (GCP): 1. Send pre-signed URL + callback URL
+ 2\. Download PDF from S3
+ 3\. Extract sections in parallel
+ 4\. Build JSON
+ AI agent (GCP) → IDP (AWS): 5. POST result to callback URL

**Pre-signed URL** is where the agent gets the file. **Callback URL** is where it sends the result.

*Diagram: A critic agent checks supplemental extraction (supplemental extraction · critic loop)*

+ PDF over 15 pages? Split into 5-page chunks
+ Extract, then merge into one JSON
+ Critic agent validates (threshold 80%)
+ Below? Refine only wrong or missing fields
+ Final JSON to the callback URL
+ Still below 80% after 2 tries: JSON is marked review required
+ PDF over 15 pages? Split into 5-page chunks → Extract, then merge into one JSON
+ Extract, then merge into one JSON → Critic agent validates (threshold 80%)
+ Critic agent validates (threshold 80%) → Below? Refine only wrong or missing fields
+ Below? Refine only wrong or missing fields → Critic agent validates (threshold 80%): max 2 tries
+ Below? Refine only wrong or missing fields → Final JSON to the callback URL

- Supplemental PDFs go to the model directly, without OCR.
- Output includes value, confidence score, mark type and bounding box (to highlight it in the PDF).
- `extract_async_upload` is handy for testing; you still need a callback URL.

### Deployment on GCP (Cloud Run)

| Setting | Value |
| --- | --- |
| Minimum instances | Financial 1, Supplemental 7 (max 10) |
| Billing | Instance-based, so long jobs aren’t cut off |
| Request timeout | 3600 seconds |

### Agent request and behaviour

| Request field | Purpose |
| --- | --- |
| Pre-signed URL | Where to fetch the document |
| Callback URL | Where to send the result |
| Identifier | Optional |
| `max_parallel_sections` | Financial 1–10, supplemental 1–20, default 10 |

- **Financial agent:** first finds and names the sections (assets, liabilities and equity), then extracts items by column. GS uses the output to validate values.
- **Supplemental:** each question becomes a JSON key, its answer the value. It can miss: one answer about digital storage came out wrong.
- **Critic step:** a refinement agent re-extracts only missing or wrong fields. A person checks anything marked review required.
- **Why instance-based billing:** with request-based, an instance could shut down while a later, long submission was still running.
- IDP calls each agent on its Cloud Run base URL. Deployment is through Terraform.

## KT-3: Extraction by business line

What gets extracted, and how it goes back, differs for each business line.

| Line | Documents | Who extracts | Output |
| --- | --- | --- | --- |
| GS | Emails, applications, SOVs, supplementals | MEA + agents | CDM JSON |
| MLB | ZIP of documents | MEA (nested JSON) | IQ format JSON |
| SB | ACORDs, declaration pages (workers comp, auto) | Textract | XML |
| Bond (part of GS) | Financial statements | Financial agent only | Not covered |
| PA (premium audit) | In development | Not MEA (accuracy too low) | Not covered |

### GS end to end

*Diagram: GS adds a human check before quoting (GS flow · 6 steps)*

+ 1\. Extraction · MEA templates + AI agents
+ 2\. Transformation · Vendor JSON becomes CDM JSON
+ 3\. Callback to GS, clearance in Glass · Then the review link is enabled
+ 4\. Human in the loop · Underwriter checks and edits values
+ 5\. Second callback with collected data · Integration step
+ 6\. Ascend · Quote, bind and policy
+ 1\. Extraction → 2. Transformation
+ 2\. Transformation → 3. Callback to GS, clearance in Glass
+ 3\. Callback to GS, clearance in Glass → 4. Human in the loop
+ 4\. Human in the loop → 5. Second callback with collected data
+ 5\. Second callback with collected data → 6. Ascend

The presenter walks through each line of business and its templates, in release order. GS comes first.

### How GS extraction runs

1. A submission arrives as an email with attachments. Formats vary widely, which is why MEA is used.
2. Classification runs first: MEA, then Textract for ACORD type.
3. The classification JSON plus database configuration decide which templates to call.
4. IDP calls MEA with the **same submission ID**. You can view each run on MEA’s platform.
5. Supplementals, financial statements and loss documents go to the agents.
6. MEA calls **notify extraction** once for each finished template.
7. IDP stores each JSON in S3, then transforms it to **CDM JSON**.

**CDM JSON holds:** metadata, email details (filled for every GS submission), clearance, risk and supplemental documents.

### Templates and call rules

| Template | When it is called |
| --- | --- |
| Clearance | Every GS product |
| SOV | Property classified **and** at least one SOV document |
| Management liability risk | Product level 2 is management liability **and** level 3 lists a coverage |
| Agent Extract / Financial agent | Supplemental, loss (“others”) or financial documents present |

### Wholesale property (released first)

- Main input is the **SOV** (statement of values), usually Excel, sometimes PDF.
- It lists address, occupancy (for example a residential condominium), stories, units and construction.
- These show how likely a loss is. Number of buildings is also captured.
- MEA extracts SOV information only, not full rating data. There is no risk template, so risk is null.
- Risk/rating extraction may be added later.

### Management liability

- Three product lines: private company preferred, private nonprofit, private health organization.
- Coverages: employment practices (EPLI), directors and officers (D&O), crime, fiduciary.
- Applications give general, insured and requested-coverage information.
- Which fields are extracted depends on what GS asked for.

### Other GS products

| Product | Status |
| --- | --- |
| Professional liability (AME, MPL, Cyber) | In prod |
| Inland marine | In prod |
| Wholesale primary casualty | Not in prod; the planned release slipped |

### Transformation

- MEA’s GS JSON is flat: an entity name, a header row, then values.
- The values stay the same; only the structure changes.
- Code handles coverage transformation. One common format covers all risk assessment.
- Each field has **key, value, source, confidence score, field location** (source file and page).
- MEA’s confidence is not reliable: almost always above 90%.

### Human in the loop (validation)

1. After extraction, IDP sends GS a callback.
2. GS completes clearance in **Glass**. Then the review link is enabled (it is also in the JSON).
3. The reviewer opens the screen with Microsoft SSO, so every edit is logged by person.
4. Status is New (editable), In progress (someone is working) or Complete. Usually one person takes one submission from the workbench.
5. Clicking a field loads the source page.
6. On submit, a second callback sends the collected data to **Ascend** for quote, bind and policy.

**Product mismatch:** Glass does not tell IDP if the user picks another product. The review screen has a dropdown of four enabled products. Choosing one shows its fields, empty if it was never extracted, for manual entry.

**Order:** extraction → transformation → human review (only if enabled) → integration (send callback).

### MLB, SB, Bond and PA

| Line | What differs |
| --- | --- |
| MLB | MEA returns hierarchical JSON. IDP converts it to MLB’s **IQ format JSON**. Extra file-handling rules. |
| SB | Workers compensation and auto. ACORDs and declaration pages, read fully by Textract. XML transformations are configured in S3; callback is **XML**. |
| Bond | A product inside GS, not a separate line. Financial statements only, sent to the financial agent. Nothing goes to MEA. |
| PA | Premium audit, claims related, in development. MEA was tried but accuracy was too low, so it won’t use MEA. |

### Follow-ups from KT-3

- The presenter will share sample inputs and outputs for GS, MLB, SB and Bond.
- One more session will cover MLB, SB and Bond in depth.
- QA showed many “complete with error” jobs because of a non-prod network issue.
- **Confirm:** MLB’s calling system name, what “book consolidation” means for SB, the upcoming item that sounds like “NABV”, and which four products are in the dropdown.

## Reference

### Glossary and open questions

| Term | Meaning |
| --- | --- |
| LOB | Line of business (MLB, SB, GS, PA, Bond) |
| Workflow ID | Number sent at intake that picks the path |
| S3 key | Path pointing to a stored file |
| Pre-signed URL | Temporary authorized link to upload or fetch a file |
| Post-back / callback URL | Where results are sent when ready |
| MEA | Outside classification and extraction vendor |
| Textract | AWS service that reads text, forms and tables |
| ACORD | Standard insurance forms |
| SOV | Statement of values: list of property details |
| CDM JSON / IQ format | Output formats for GS / MLB |
| Human in the loop | Screen where a person checks extracted values |
| Glass / Ascend | GS apps for clearance / quote, bind, policy |

**Ask in the next session**

- [ ] Has the GS release gone live?
- [ ] When does the APIC to Apigee move happen (said 2–3 months), and why?
- [ ] When one chunk fails extraction, is only that chunk retried? (asked at the end of KT-2)
- [ ] How do `extract` and `extract_simple` differ?
- [ ] What happens if MEA never calls back?
- [ ] How does validation work outside GS?
- [ ] Coming sessions: MLB, SB and Bond in depth, plus the business side (24th)
- [ ] Get the sample input and output files the KT-3 presenter offered
