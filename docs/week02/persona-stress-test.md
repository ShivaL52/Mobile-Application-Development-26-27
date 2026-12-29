# Week 2 – Persona Stress Test: Jharna Thapa Hypothetical name 

**Date:** 29 Dec 2026
**Workshop activity:** Persona swap and stress test (Week 2 slides)


---

## 1. Method

- I interviewed the real person my persona is based on: a Nepali student searching for a single room in Woking. This is a short interview, one of the lightweight research methods in the Week 2 slides.
- Questions 1–4 (when and where she searches, budget, how she checks availability, what she did after finding a room already booked) are.
- Question 5 (what kind of app would help) is as the developer, based on her experience.
- 

---

## 2. Findings

| Question | Answer | Source |
|---|---|---|
| When and where do you search? | On her mobile phone, mostly in the morning and during the daytime. | Interviewee |
| What is your budget? | £450–£475 per month for a single room, a little more if the room is good and worth the price. | Interviewee |
| How do you know a room is available? | She has to call the advertiser or landlord. She cannot always trust the availability shown in online adverts. | Interviewee |
| What happened when a room was already booked? | She felt disappointed and frustrated, and annoyed because the app still showed the room as available. She then asked classmates, previous flatmates and colleagues if they knew of any rooms. | Interviewee |
| What kind of app would help? | An easy-to-use app with accurate, regularly updated availability that matches reality. All details (description, rent, deposit, bills, payment methods, other charges) explained clearly before booking. Reliable information about the property and landlord, so a tenant does not pay a deposit and move in only to find problems with condition, safety or legal requirements. | |

---

## 3. Weaknesses found in the original persona

| # | Weakness | What the test showed |
|---|---|---|
| 1 | Context of use was vague ("when she needs accommodation") | She searches **on mobile, mornings and daytime**. |
| 2 | No budget | **£450–£475/month**, slightly flexible for a good room. |
| 3 | Frustration covered only the "already booked" moment | It also includes **emotion** (frustration, annoyance) and a **workaround**: falling back on personal contacts. |
| 4 | Pain points were only about availability | Two new pain points: **unclear costs** before booking, and **fear of hidden problems** after moving in (condition, safety, legal). |
| 5 | Pain points 1–3 overlapped | They can be merged into one: *listings do not show real availability*. |

**What got sharper:** Jharna's core problem is **trust**. She cannot trust that what the app shows (availability, costs, the property itself) is true.

---

## 4. Impact on RoomPaau user stories (needs, not solutions)

The slides say stories should state a **need**, not a solution. Draft directions to turn into full stories with acceptance criteria in task #4:

| Need from findings | Possible user story direction |
|---|---|
| Trust availability | As Jharna, I want to know whether a room is still available before I contact anyone, so that I don't waste time on booked rooms. |
| Know how fresh a listing is | As Jharna, I want to know how recently a listing was updated, so that I can judge whether it is still accurate. |
| Search within budget | As Jharna, I want to see only rooms within my budget, so that I can focus on rooms I can afford. |
| Understand all costs | As Jharna, I want to see all costs before booking, so that I am not surprised by extra charges. |
| Avoid hidden problems | As Jharna, I want enough information about the property to judge whether it is safe and legal, so that I don't face problems after moving in. |
| Search on the go | (Context, not a story) Mobile-first design for short daytime sessions. |

---

## 5. My design suggestions, with scope notes

These are **my own suggestions**. Scope notes were added to check feasibility for a 12-week solo build.

| Suggestion | Scope note |
|---|---|
| Availability status: Available / Reserved / Booked | Realistic. Likely a Must. |
| Visible "last updated" date | Realistic. Likely a Must. |
| Rent filter (e.g. £450–£475) | Realistic. A general min/max filter covers this. |
| Clear deposit, bills and upfront-payment information | Realistic as displayed information. |
| Verified landlord and property information | **Advanced.** Real verification needs identity and licence checks. Simpler version: provider enters details (e.g. HMO licence number) and the app shows them, clearly marked as *not verified*. |
| Share listings with friends and classmates | Realistic (share link). Matches my real workaround of asking contacts. Could or Should. |
| Clear booking and payment confirmation | **Advanced** if it means real payments. The project plan treats real payments and deposits as out of scope. Simpler version: a viewing request with a confirmation message. |

---

## 6. Next steps

1. Update the persona with the findings in Section 3.
2. Write full user stories with acceptance criteria (task #4).
3. Prioritise with MoSCoW, keeping 5–8 Must stories (task #5).
