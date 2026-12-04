# আমারকৃষি (AmarKrishi)

**A Bengali-first agricultural supply-chain coordination platform for Bangladesh.**

আমারকৃষি (AmarKrishi) is a platform concept designed to improve agricultural supply-chain coordination in Bangladesh by connecting small-scale farmers, traders, and bulk buyers.

The platform aims to aggregate produce from multiple farmers, coordinate procurement and transportation, and make agricultural transactions more transparent.

> **Project status:** This repository contains a frontend-only prototype developed for Aethermind 2026. It is not a live agricultural marketplace. Preloaded dashboard figures and records are illustrative demo data.

## Problem Statement

Small-scale farmers often struggle to access larger markets and reliable buyers. On the other hand, retailers and bulk buyers need consistent quantities of agricultural products but may face difficulties coordinating procurement from multiple individual farmers.

Fragmented supply chains can lead to inefficient coordination, uncertain pricing, additional costs, and unnecessary delays.

## Our Solution

আমারকৃষি proposes a coordinated agricultural supply-chain platform that:

- Helps organize agricultural supply from multiple farmers.
- Aggregates smaller quantities to fulfil larger buyer demands.
- Facilitates procurement coordination between farmers and traders.
- Supports transportation and collection coordination.
- Tracks quality, weight, delivery, and settlement records.

### Proposed Workflow

1. Farmers report their available produce through a planned Bangla voice helpline.
2. Supply information is organized and verified.
3. Buyers submit their agricultural product requirements.
4. The platform identifies matching supplies from multiple farmers.
5. Traders coordinate procurement and collection.
6. Quality, weight, and delivery information are recorded.
7. Payment and settlement records are maintained.

**Note:** The AI-powered voice helpline is a future product concept. It is not implemented in the current prototype. Farmers are not expected to operate the web dashboard directly in the proposed model.

## Key Prototype Features

- Bengali-first landing page and trader dashboard.
- Farmer supply management interface.
- Buyer demand management interface.
- Procurement matching demonstration.
- Sample agricultural supply and demand records.
- Add and manage farmer and buyer records.
- Browser-local data persistence using `localStorage`.
- Procurement order demonstration.

## Prototype Limitations

This version is a static frontend prototype.

- No backend server or database.
- No real-time agricultural market data.
- No live AI voice agent.
- No actual GPS or logistics tracking.
- No payment gateway or real financial transactions.
- No external API integration.
- Newly added records are stored locally in the browser and do not synchronize across devices.

Preloaded figures and records are sample data, not verified market information.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage
- Google Fonts

No framework, package manager, or build process is required.

## How to Run Locally

1. Clone or download this repository.
2. Keep `index.html` and the `assets/` directory together.
3. Open `index.html` in a modern web browser.

```bash
git clone <YOUR_REPOSITORY_URL>
cd AmarKrishi
open index.html
```

On Windows, you can open `index.html` directly or use:

```powershell
start index.html
```

## Deployment

The prototype can be deployed using GitHub Pages.

1. Push the project to a public GitHub repository.
2. Navigate to **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` directory.
5. Save and wait for deployment.

**Live Demo:** Add your deployed website URL here.

## SDG Alignment

আমারকৃষি primarily aligns with:

**UN Sustainable Development Goal 2: Zero Hunger**

- **Target 2.3:** Improving the productivity and income of small-scale food producers through better market access.
- **Target 2.c:** Improving the functioning of food commodity markets and access to timely market information.

Potential future evaluation metrics include:

- Farmer net selling price.
- Time required to find a buyer.
- Procurement coordination costs.
- Order fulfilment rate.
- Successful delivery rate.
- Post-harvest losses.

These are intended outcomes and evaluation metrics, not measured results.

## AI Tools and Third-Party Resources

- **ChatGPT (OpenAI):** Used for development assistance, debugging, documentation, and prototype refinement.
- **Google Fonts:** Used for typography.

Update this section to accurately disclose all AI tools, APIs, and open-source resources used by the team.

Any AI-generated images or videos included in project submissions should be clearly labelled.

## Team Members and Contributions

Replace the placeholders with the actual registered team members and their contributions.

| Team Member | GitHub Username | Contribution |
|---|---|---|
| Member 1 | @username | Project development |
| Member 2 | @username | UI/UX design |
| Member 3 | @username | Research and documentation |
| Member 4 | @username | Development and testing |

Make sure the listed members and contributions accurately represent the team's work.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Aethermind 2026 | AmarKrishi (আমারকৃষি)**
