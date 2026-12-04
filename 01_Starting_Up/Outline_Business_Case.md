# Outline Business Case

**Project:** Integrated Digital Care Coordination System (IDCCS)
**Stage:** Starting up a Project
**Prepared by:** Project Manager
**Approved by:** Executive (pending)
**Note:** Simulated project. All organisations, costs, scores and figures are fictional.

## 1. Reasons for the project
People living with motor neurone disease (MND) rely on many services, including community nursing, therapy teams, hospital specialists, palliative care and social care. Each service holds its own records, so information can be duplicated, delayed or missed. This affects communication between teams and continuity of care.

The ICB Digital Transformation Programme wants to explore whether a shared digital care record would improve how information is shared for older people living with MND.

## 2. Business options

| Option | Description | Advantages | Disadvantages |
|---|---|---|---|
| 1. Do nothing | Keep current separate records | No cost, no disruption | Problems continue: duplication, delays, missed information |
| 2. Do the minimum | Improve email and phone communication between teams, with shared templates | Low cost, quick to start | Does not give a single up-to-date view; relies on people remembering to share |
| 3. Adapt an existing system | Extend or configure an existing shared care record to meet the needs of MND care | Faster, lower cost, proven technology | May not fit MND needs fully; depends on supplier and existing contracts |
| 4. Design new software | Design and develop a new shared digital care record built around MND care | Tailored to user needs, including accessibility; full control of design | Highest cost and risk; long delivery time; heavy clinical safety and data protection work |

**Recommended option:** Option 4 in prototype form only. This project will design and test a clickable prototype of new software to find out what users need. It will not build a live system. The prototype gives the evidence to decide later between adapting an existing system (Option 3) and a full build (Option 4), which will be assessed in the full Business Case during Initiating.

See `Option_Appraisal_Decision_Tree.md` for how this option was selected.

## 2a. Option appraisal (weighted scoring)

Each option is scored 1 (poor) to 5 (good) against five criteria. Weights show how important each criterion is. Scores are illustrative and would be agreed by the Project Board.

| Criterion | Weight | 1. Do nothing | 2. Do the minimum | 3. Adapt existing | 4. Design new (prototype) |
|---|---|---|---|---|---|
| Meets user needs, including accessibility | 30 | 1 | 2 | 3 | 5 |
| Delivery risk (5 = lowest risk) | 20 | 5 | 4 | 3 | 3 |
| Cost (5 = lowest cost) | 20 | 5 | 4 | 3 | 2 |
| Speed to first benefit | 15 | 1 | 3 | 4 | 2 |
| Evidence for a later decision | 15 | 1 | 2 | 3 | 5 |
| **Weighted score (out of 100)** | | **52** | **59** | **63** | **71** |

Weighted score = sum of (weight × score) ÷ 5.

**Result:** Option 4 scores highest, mainly because it best meets user needs and produces the strongest evidence. It scores lower on cost and speed, which is why the project stops at a prototype.

**Sensitivity check:** If cost were weighted much more heavily, Option 3 would move ahead. The full Business Case will test this.

## 3. Expected benefits

| Benefit | Who benefits | How it could be measured |
|---|---|---|
| Better communication between care teams | Staff, patients | Fewer missed handovers in test scenarios and user feedback |
| Improved continuity of care | Patients, carers | Patients and carers repeat their story less often |
| Less duplicated information | Staff | Less time spent re-entering or searching for information |
| Patients and carers can see and add to their care information | Patients, carers | Feedback from fictional personas and user testing |
| Evidence to support a future decision on a full system | ICB | Evaluation report at project close |

## 4. Expected dis-benefits
- Staff time needed for user testing and training
- Temporary extra workload during the trial
- Possible concerns about who can see sensitive information
- Some users may find digital tools harder to use without support

## 5. Timescale (outline)

```mermaid
gantt
    title IDCCS indicative timescale
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Starting up
    Starting up a Project           :su, 2026-12-07, 2w
    Authorise initiation            :milestone, m1, after su, 0d
    section Initiating
    Initiating a Project            :ip, after su, 3w
    Authorise delivery stage        :milestone, m2, after ip, 0d
    section Delivery
    Requirements and analysis       :req, after ip, 3w
    Prototype design                :proto, after req, 2w
    Testing and evaluation          :test, after proto, 2w
    section Closing
    Closing a Project               :cp, after test, 2w
    Project closed                  :milestone, m3, after cp, 0d
```

Overall: approximately 14 weeks. The dates are indicative only and will be confirmed in the Project Plan during Initiating. The Project Board approves the move from each stage to the next.

## 6. Outline costs (fictional)

| Cost area | Estimate |
|---|---|
| Project management and business analysis | £20,000 to £30,000 |
| Prototype design and development | £15,000 to £25,000 |
| User testing and accessibility review | £5,000 to £10,000 |
| Clinical safety and information governance support | £5,000 to £10,000 |
| Contingency (about 10%) | £5,000 |
| **Total for this project** | **£50,000 to £80,000** |
| Full software build (out of scope) | Not included. To be costed in the full Business Case if the project proceeds |

## 7. Investment appraisal (outline)
This project is a low-cost exploration. Its value is in the evidence it produces on whether to adapt an existing system or build new software. A full appraisal, including estimated time savings and wider benefits, will be prepared in the full Business Case during Initiating.

## 8. Major risks

| Risk | Effect | Initial response |
|---|---|---|
| Clinical safety or data protection requirements are underestimated | Delay or redesign | Involve clinical safety and information governance early |
| Stakeholders disagree on what information to share | Unclear requirements | Hold stakeholder sessions and agree a shared scope |
| The prototype is not accessible for people with limited mobility, speech or dexterity | Product not usable by the main user group | Make accessibility a quality criterion and test with scenarios |
| Scope grows into a full build | Cost and time overrun | Agree scope in the Project Brief and use change control |
| Lack of clinician time for testing | Weak evidence | Plan short testing sessions early |

## 9. Recommendation
Proceed with Option 4 in prototype form and move to preparing the Project Brief. The full Business Case will be developed in Initiating.
