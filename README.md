<img width="100%" src="./profile.svg" alt="Yaswanth Reddy Dondeti · Full-stack engineer" />

I build web apps and APIs with **Python, TypeScript and React**. I’m interested in how people make sense of data, whether they’re tracking checkout queues or searching a catalogue in their own words.

**[Open the dashboard ↗](https://store-intelligence-gamma.vercel.app/)** · [System design](https://github.com/yaswanth-reddy14/store-intelligence-ai-retail-analytics/blob/main/docs/DESIGN.md) · [LinkedIn](https://www.linkedin.com/in/yaswanthreddy-dondeti-b92625264/) · [All repositories](https://github.com/yaswanth-reddy14?tab=repositories)

## Selected work

### [Store Intelligence](https://github.com/yaswanth-reddy14/store-intelligence-ai-retail-analytics)

I turned eight video clips into **418 store events** and paired them with **24 invoices**. The dashboard shows where shoppers drop off between entering a store and making a purchase.

`FastAPI` `PostgreSQL` `Redis Streams` `React`

<details>
<summary><strong>Why did one store record 210 events but show ₹0 in sales?</strong></summary>

I matched the store IDs in the video events against the sales export. All 24 invoices belonged to the other store. The second store had foot traffic, but the export couldn’t tell me whether anyone bought anything.

My next change would be to label a missing feed **sales data unavailable**. A manager needs to know the difference between a quiet day and a failed data import.

[Read about the dataset](https://github.com/yaswanth-reddy14/store-intelligence-ai-retail-analytics#dashboard-data-provenance)

</details>

### [SHL Assessment Search](https://github.com/yaswanth-reddy14/shl-project)

I built a chat assistant that helps hiring teams search **377 assessments**. Python ranks the results and selects valid catalogue links. Gemini explains the shortlist, so search still works when the model is offline.

`Python` `FastAPI` `FAISS` `BM25`

<details>
<summary><strong>Which search strategy worked best?</strong></summary>

I replayed the same 10 test conversations and measured how many relevant assessments appeared in the first 10 results.

| Search strategy | Mean Recall@10 |
| --- | ---: |
| One vector query | 41.1% |
| Separate queries for each requirement | 39.6% |
| Vector search with keyword matching | **52.8%** |

Splitting the query alone hurt recall. Combining semantic similarity with exact keyword matches improved it by **11.7 percentage points** over the original search.

[Read the evaluation notes](https://github.com/yaswanth-reddy14/shl-project/blob/main/APPROACH.md)

</details>

## More projects

**[Mess Cards](https://github.com/yaswanth-reddy14/Mess_Cards)** · Students compare up to three local meal plans side by side. Owners keep weekly menus and prices up to date.

**[Loan Eligibility Engine](https://github.com/yaswanth-reddy14/loan-eligibility-engine)** · Filtering products in SQL cut eligibility comparisons from 30,000 to 13,302 for 10,000 test borrowers. The engine saves progress so interrupted batches can resume.

**[CiviX](https://github.com/yaswanth-reddy14/Civix-Civic-Issue-Reporting-and-Tracking-App)** · Residents report local issues with a photo and map pin. I revised the reporting form after a demo and built role-based APIs for case assignment and tracking.
