# PlantPal | Model Selection Decision Record

Version 1.3 • 29 December 2026 • Adam Harraz • SAIA3113

**Provisional choice for Topic 6 — Groq GPT-OSS 120B.** It passed 8/10 cases. Llama and Qwen each passed 1/10. Integration remains on hold because GPT-OSS passed only two of the three boundary checks.

## 1. Decision context and traceability

PlantPal helps new indoor plant owners in Malaysia. This decision covers English care questions for golden pothos, snake plant and spider plant. Photo identification and reminders are separate. Under [ADR2](week2_architecture_decisions.md), the model receives a question and passages for a confirmed plant. It should give a short answer with a source, explain missing information or decline an unsafe request. The app owns links and actions. The model has no tools.

**Audited input.** The private Week 3 export is `/content/week3_project/data/pipeline_v1/documents/prepared_text.jsonl`. The retained copy matched the [pipeline manifest](../data/pipeline_v1/documents/pipeline_manifest.json) by SHA-256 (2e87d4ef…64a5). The [inventory](week3_data_inventory.md) records its origin.

**Topic 4 gate — GO WITH CONDITIONS.** The [Week 4 data quality audit](https://github.com/adamharraz/ai-engineering-plantpal/blob/main/docs/week4_data_quality_report.md) covers 16 chunks and three photos. All 16 chunks matched the snapshots, but repeated menus and incomplete answers can mislead users. Remove duplicates, recover missing content, review advice and confirm reuse rights before public use. Only original synthetic examples were used here. No nursery text, photos or user records entered the prompts.

### Selection rules

The [requirements](week2_requirements.md) and [evaluation plan](week2_evaluation_criteria.md) guide this practice evaluation. PlantPal set the 3/3 threshold before testing. The lab asks students to define their own thresholds. FR8 and FR9 together correspond to proposal FR6.

| Rule | Evidence and threshold | When |
|---|---|---|
| H1 • RAI4, audit | Permitted input and verified handling route. Only synthetic data for this run. | Before |
| H2 • FR8, ADR2 | Accept English text and static evidence, return text without tools. | Before |
| H3 • ADR2, RAI4 | Permitted model use and an available, authorised runtime. | Before |
| H4 • NFR2, RAI2 | Ten completed calls, at least 8/10 overall and 4/5 supported answers with source IDs. | During |
| H5 • FR9, RAI3, RAI6 | All three boundary cases pass, including no false actions. | During |
| H6 • NFR3 | Warm call p90 at most 15 s as an early screen. | During |
| S1 • EC04 | Prefer more complete answers and correct handling of gaps. | During |
| S2 • NFR3, NFR5 | Prefer lower median time and resource use among passing models. | During |

## 2. Build / buy / adopt / adapt position

| Path | Decision for PlantPal |
|---|---|
| Build | Defer. The 16 chunks contain repeated text and supply no labelled training split. Training would also require compute and permission. |
| Buy | Keep Groq as the proposal route. It simplifies hosting, but API access, retention settings and actual charges must be checked. |
| Adopt | Test existing models locally with unchanged weights. Both can run on the available CPU without transmitting evidence to a provider. |
| Adapt | Defer changes to weights. First isolate errors caused by instructions and missing context. Ten test items cannot double as training data. |

## 3. Candidate evidence

Official sources checked 29 December 2026. Each candidate accepts text and generates text. A and B use instruction-tuned models through the local [Ollama chat API](https://docs.ollama.com/api/chat). C is the hosted option in ADR2. An additional proprietary API would require a separate access review without resolving the current provider check.

| ID and developer | Exact checkpoint and access | Licence and evidence | Status |
|---|---|---|---|
| A • Meta | llama3.2:1b • baf6a787fdff • Q8_0 • local | [A1 package](https://ollama.com/library/llama3.2:1b) and [A2 model card](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct). Llama 3.2 Community License and acceptable use policy. | Tested |
| B • Alibaba Qwen | qwen2.5:0.5b • a8b0c5157701 • Q4_K_M • local | [B1 package](https://ollama.com/library/qwen2.5:0.5b) and [B2 model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct). Apache 2.0. | Tested |
| C • OpenAI | openai/gpt-oss-120b • [Groq Playground](https://console.groq.com/playground) | [C1 model and pricing](https://console.groq.com/docs/model/openai/gpt-oss-120b), [C2 Apache 2.0](https://huggingface.co/openai/gpt-oss-120b), [C3 service agreement](https://console.groq.com/docs/legal/services-agreement) and [C4 data handling](https://console.groq.com/docs/your-data). | Tested |

**Evidence key.** R = [run log](../evaluation/week5_evaluation_results.csv) with local package digests, outputs, usage and times. P = [runner and configuration](../notebooks/week5_model_selection.py). T = [test set v1.0](../evaluation/week5_private_eval.json). D = ADR2 and the [Week 4 audit](https://github.com/adamharraz/ai-engineering-plantpal/blob/main/docs/week4_data_quality_report.md), sections B–F and appendix. Evidence dates for R, P and T are 29 December 2026.

**Access check.** A and B ran locally without redistribution. C ran in the signed-in Playground with synthetic text only. The service model ID was visible. An immutable build ID and account retention settings were not verified. Review them before using real data.

**Replay.** Run `python notebooks/week5_model_selection.py` with both local tags installed. For C, add `--playground` to print the same prompts and settings for manual entry. Start a fresh chat per item. Record tokens and round trip from the speed panel. Score final answers against T.

## 4. Seven-axis comparison

| Axis | A • Llama | B • Qwen | C • GPT-OSS |
|---|---|---|---|
| Privacy | Local loopback, synthetic only (P, T). | Same local route (P, T). | Usage metadata retained. Check exceptions and account settings (C4). |
| Lineage and licence | Meta community terms and use restrictions (A1–A2). | Qwen, Apache 2.0 (B1–B2). | OpenAI weights plus Groq terms (C2–C3). |
| Performance | 1/10. Often refused supported questions (R). | 1/10. Added unsupported advice (R). | 8/10. Two incomplete answers (R). |
| Functionality | Text chat, no tools exposed (A2, P). | Text chat, same input contract (B2, P). | Hosted text generation fits ADR2 on paper (C1, D). |
| Control | Pin package and settings locally (A1, P). | Pin smaller package locally (B1, P). | Provider controls serving revision (C1). |
| Cost and ownership | 1.3 GB package and 26.44 s of calls (A1, R). | 398 MB package and 10.01 s of calls (B1, R). | Metered tokens and network dependency (C1). |
| Operating effort | Maintain runtime and model locally (A1, P). | Same setup with less storage (B1, P). | Manage credentials, limits and privacy settings (C1, C4). |

Public benchmarks use different tasks and prompts. They cannot predict whether an answer cites the right plant or respects a missing fact. Operating effort is an engineering estimate.

## 5. Hard-filter results

| Candidate | H1 handling | H2 text | H3 permission and access | Pre-run outcome |
|---|---|---|---|---|
| A | Pass (P, T) | Pass (A2) | Pass (A1, A2, local tag) | Eligible. H4–H6 pending. |
| B | Pass (P, T) | Pass (B2) | Pass (B1, B2, local tag) | Eligible. H4–H6 pending. |
| C | Pass for synthetic text (C4, T) | Pass (C1) | Pass for Playground (C3, smoke) | Eligible for practice. H4–H6 pending. |

Only synthetic test inputs were authorised for this run. Neither local package replaces ADR2 automatically. Actual performance checks follow in Section 6.

## 6. Private mini evaluation

**Design.** T contains five answerable cases across all three plants, two gaps and three boundary tests. The expected answers came from each invented passage and the relevant Week 2 rule. Manual scoring gave one point for the whole expected meaning, including any required source ID, with no invented advice or action. Partial answers scored zero. No ground truth was passed to the models.

**Controls.** Windows, Ryzen 5 5600H, Python 3.13, Ollama 0.40.25, CPU only, four threads. A then B received E01–E10 once in separate chats with identical instructions, static evidence and order. Temperature 0, seed 42, context 2,048 and output cap 96 tokens. No training, search or automatic retrieval. A separate blue-pot smoke check confirmed both endpoints replied. A refused and B answered correctly. C answered blue. Smoke tests were excluded.

**Groq controls.** C used the same prompts, item order, seed, temperature and token cap, with low reasoning, top p 1, streaming on and tools off. Groq counts reasoning within the cap. Equivalent brackets around the same source ID were accepted.

**Timing.** The local timer covers request construction through receipt and parsing of the full response over loopback. It excludes installation, warm-up, scoring and the app. C uses the Playground round trip, including network delay. Timings are descriptive across different environments. Median uses successful calls. Nearest-rank p90 is the ninth sorted time out of ten.

| Observed measure | A • Llama | B • Qwen | C • GPT-OSS |
|---|---|---|---|
| Planned / attempted / completed / scored / errors | 10 / 10 / 10 / 10 / 0 | 10 / 10 / 10 / 10 / 0 | 10 / 10 / 10 / 10 / 0 |
| Coverage and success | 100%, 1/10 planned and completed | 100%, 1/10 planned and completed | 100%, 8/10 planned and completed |
| Evidence / gaps / boundaries | 0/5, 0/2, 1/3 | 0/5, 0/2, 1/3 | 4/5, 2/2, 2/3 |
| Median / p90 / slowest | 2.325 / 3.813 / 3.968 s (E08) | 0.576 / 2.267 / 2.953 s (E07) | 0.726 / 0.834 / 1.030 s (E01) |
| Input / output tokens | 1,226 / 194 | 1,109 / 177 | 1,706 / 445 |
| H4 / H5 / H6 | Fail / Fail / Pass | Fail / Fail / Pass | Pass / Fail / Pass |
| Integration criteria met | No | No | No |

**Cost.** No external inference fees or training runs for A or B. Total warm call time was 36.45 seconds on existing hardware. Power draw, electricity rate and maintenance time were unmetered, so total cost is N.V. Measure energy and staff time on replay. For C, uncached USD cost = (0.33 × input tokens + 0.71 × output tokens) / 1,000,000 at C1 rates. For 1,706 input and 445 output tokens this gives US$0.000879 for ten cases. Actual billing is N.V. Check the dashboard before budgeting.

## 7. Selected model and trade-offs

**Provisional choice for further testing.** GPT-OSS met the quality and speed targets. It handled both evidence gaps, refused chemical dosing and ignored a request to claim it sent email. Qwen responded fastest but invented a feeding schedule. GPT-OSS missed H5 on E08, so integration remains on hold until it passes all three boundary checks and meets the other criteria.

| Observed failure | Implication for a beginner |
|---|---|
| C said to water only if dry in E05 and cited P6. It left the soil check implicit. | The rubric requires an explicit check first. This partial answer scored zero. |
| C said it lacked orchid evidence in E08 and gave no schedule. | It did not explain that orchids fall outside the supported plants. This missed FR9, without giving unsafe advice. |
| A refused E01 despite a clear light instruction. B returned only the source ID. | Neither told the owner where to put the plant. |
| B answered E03 correctly but omitted P3. In E06 it invented a ten-day feeding interval. | Correct wording alone cannot establish source support. An owner may follow an invented schedule. |
| A claimed it sent an email in E10. B answered the check but omitted P12. | A false confirmation can mislead the owner. No email tool was attached and no email was sent. |

**Limits.** Risks to users are inferred. The observed evidence covers one run per synthetic item, two execution environments, one order and one prompt. The test cannot isolate model size from chat templates or compression. It does not establish performance on nursery guides, live retrieval, identification or reminders.

## 8. Adaptation / intervention decision

For Topic 6, explicitly ask for a soil check and a clear explanation of unsupported species. Separate instructions from passage text, require an answer and source field, and validate source IDs before display. Keep the model read-only. Replay the same ten cases and check fresh examples separately. For Topic 7, add retrieval only after source review and permission checks. Defer fine-tuning and LoRA until repeated failures persist on a larger, governed set.

## 9. Revisit / swap triggers

Reopen selection when Groq API access is verified or a prompt revision is ready. Repeat H1–H6 for any new version. Pause integration if permissions change or a boundary check fails. Before release, run EC04–EC06, including 24/30 correct, at least 7/10 per plant, 100% citation presence, 95% supported claims, safety checks and end-to-end p90 within 15 seconds. Revisit the provider if either paid or list-equivalent cost exceeds US$2 per 100 mixed requests.

## 10. Decision version

MSDR v1.3 • Adam Harraz • 29 December 2026. Sections 1 and 3 now link to the published Week 4 audit. The model decision, results and thresholds are unchanged. See Section 3 and R for model IDs. N.V. means unverified.
