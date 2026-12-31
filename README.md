# Nordbank on Azure · Checking the evidence behind an AI reply

I built a policy assistant and Linux operations desk for a fictional Nordic bank. A chatbot can cite the right policy and still invent a deadline. My service checks the numbers in a proposed reply against the paragraphs it actually retrieved.

[**Compare the three cloud architectures in Claude**](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm)<br>
[**Azure design, architecture diagram and interactive example**](https://claude.ai/artifact/VTwL1JQZ3iVENk1HJzPzvg)

To try the service, choose **Open the Azure demo** in the design. Select **Policy assistant** and ask “How fast is a replacement card delivered?” Use fictional data only. **Rules & excerpts** works without model calls.

## Cloud services and vendors

**Microsoft Azure · 6 services and capabilities in the public demo.** The backend uses Azure OpenAI through Microsoft Foundry, so Microsoft is the only cloud vendor for this deployment.

| Area | Count | Microsoft services and capabilities |
|---|---:|---|
| Hosting | 1 | Azure App Service |
| Models and safety | 3 | Microsoft Foundry, Azure OpenAI, Azure AI Content Safety |
| Identity and permissions | 2 | Microsoft Entra ID, Azure role-based access control (RBAC) |

The separate protected deployment design also covers Azure Container Apps, Container Registry, Blob Storage, Azure Monitor and Log Analytics. Those components are outside the public demo count.

## A valid citation with a wrong deadline

The group policy allows five banking days for standard delivery. I tested three scripted replies to the same question without specifying a country.

| Draft reply | Cited paragraph | Decision |
|---|---|---|
| Delivery takes 5 banking days. | `POL-CARD-01#2` | Accept for review. The group policy supports the number. |
| Delivery takes 77 days. | `POL-CARD-01#2` | Withhold. The cited paragraph contains no 77-day deadline. |
| Delivery tomorrow. | `POL-CARD-01-NO#2` | Withhold. The Norwegian version was outside the search scope. |

The same paragraph also mentions two days for express delivery. I added local tests that swap the two deadlines while keeping the citation and both numbers valid. The check now matches the number to the delivery method and distinguishes calendar days from banking days. A staff member still reviews the conditions before sending a reply.

## How I built it

- **Azure App Service** hosts the browser and FastAPI service on a Linux F1 plan in Sweden Central.
- **Microsoft Entra ID** supplies a managed identity so the backend can call Microsoft Foundry without embedding a model key in the browser.
- **Azure AI Content Safety** screens prompts and evidence. **Azure OpenAI** provides embeddings and generates structured replies.
- **Python** selects the policy version, checks citations and numeric claims, and keeps customer and fleet actions subject to human approval.

## What I verified

In December 2026, live Azure AI returned the expected replacement-card citation and routed a Swedish lost-card message after masking the sample email address. All eight workflows returned successful responses in rules mode on desktop and mobile. The incident report identified change `CHG-1045` through the rule-based fallback.

I also reduced the normal drafting path from three generation calls to two in local tests by reusing the screened English triage summary for retrieval. Screening and embedding calls count separately.

