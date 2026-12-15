# Rongze Ma | IT project portfolio

I completed my Master of Information Technology studies at Monash University in 2026. I’m based in Melbourne and looking for graduate roles and internships in business analysis and digital product delivery.

[LinkedIn](https://www.linkedin.com/in/rongze-ma) · [Email](mailto:rongzema44@gmail.com) · [GitHub profile](https://github.com/rongzema44-ui)

## Selected university projects

| Project | What I worked on |
| --- | --- |
| [PlaceAhead 2050](#placeahead-2050) | Comparing three Victorian suburbs side by side |
| [LoopLocal Melbourne](#looplocal-melbourne) | Turning recycling advice and event registration into testable user journeys |
| [Greener AI Infrastructure](#greener-ai-infrastructure) | Comparing energy trends across countries and units of measurement |
| [Aussie EcoLens](#aussie-ecolens) | Finding wildlife images by uploading a reference photo |
| [RecycleRight](#recycleright) | Tracking recycling habits and keeping saved items in sync |

## PlaceAhead 2050

**Front-end developer · Six-person team · FIT5120 · Completed October 2026**

How can someone compare housing costs and access to services without switching between suburb profiles? I built the comparison page for our team’s Victorian liveability prototype.

- Translated Figma designs into a responsive view showing **up to three suburbs** across **ten indicators**, including school quality, public transport and access to healthcare.
- Added a searchable selector with keyboard navigation and a message when a search returned no matches.
- When a user picked a suburb that was already on screen, the two columns swapped places. This kept the comparison distinct without losing the previous selection.

The prototype labelled demonstration data so readers could distinguish sample values from observed results.

*Vue 3 · TypeScript · Figma · Vite*

## LoopLocal Melbourne

**Individual project · FIT5032 · Completed October 2026**

I designed a Melbourne recycling guide that connects residents with local activities. Three user personas and nine wireframes helped me map the steps from looking up an item to registering for an event.

- Built filters for event type, language and available places. The registration form asks volunteers for a role and takes users to the first field that needs attention.
- Wrote **16 automated tests** using the Node.js test runner to check registration, booking conflicts and recycling recommendations.

One booking rule illustrates how I translated a requirement into tests. A workshop ending at 2 pm and another starting at 2 pm can both be booked. A second workshop starting at 1:30 pm on the same day creates a conflict.

*Vue 3 · JavaScript · Vite · Node.js*

## Greener AI Infrastructure

**Individual data analysis project · Completed June 2026**

How did electricity demand and economic activity change in Australia and the United States? I combined data from the World Bank, IEA and AEMO to explore energy use, data centres and renewable infrastructure.

- Cleaned and reconciled the data in Python. I set **2018 = 100** for selected measures so readers could compare growth rates across different units.
- Built interactive D3.js charts and maps with country and year filters, and used Tableau to explore patterns.
- Documented data sources, assumptions and the limits of illustrative map inputs in an Australian infrastructure planning brief.

*Python · pandas · D3.js · Tableau · GeoJSON*

## Aussie EcoLens

**Front-end and API developer · Four-person team · Completed June 2026**

I built the upload, search and notification interfaces for a wildlife media library and integrated Amazon Cognito sign-in.

For image search, my AWS Lambda function sent a reference image to Google Cloud for recognition, matched the returned tags against DynamoDB records and generated temporary S3 links to the results. I wrote **ten unit tests** with simulated cloud responses to check the search logic.

*React · TypeScript · AWS Lambda · DynamoDB · Google Cloud · Terraform*

## RecycleRight

**Android developer · Four-person team · Completed May 2026**

I developed the Favourites and Statistics screens for an Android recycling assistant. Users could filter saved items, undo a deletion and review weekly, monthly or all-time totals.

I built charts for category mix, sorting accuracy and progress towards a goal. I also traced a duplicate-key error to the way Firestore updates were written to the local Room database and fixed the conflict.

*Kotlin · Jetpack Compose · Room · Firestore*

---

These are academic projects. The summaries describe my own contributions. Course and team source repositories remain private.
