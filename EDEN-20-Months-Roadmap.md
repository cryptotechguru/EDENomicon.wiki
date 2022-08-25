NOTE: This is a draft document for planning and collaboration purposes.

# GOAL: To release a public reference implementation of the EDEN Protocol, enabling _decentralized product supply chain traceability_. 

EDEN will provide the UI and API needed to capture the stories of our products.

Our users need to differentiate their products in a commoditized market. EDEN provides an environment where a farmer producing a better-quality good (ex: organic farming, particular terroir, etc) can document these qualities and safely share the information with 3rd parties to reach a more accurate valuation of the associated product. 

The EDEN protocol facilitates association of documented *evidence* to any number of product *claims* that compose a product's *story*. These stories can contain extremely valuable data. EDEN makes use of blockchain technology to protect product data and data authorship rights. 

## Planning the Ethical Data Exchange Network

This is a first draft of a roadmap that will contain a list of deliverables spread over a period of 20 months. Each month-long _sprint_ will have a specific set of deliverables and will engage a team of up to 9 individuals forming the project's core team. 

Each core team members will be expected to have 20+ hours of availability / week, with the majority of members operating at 35 hours / week. 

This plan will also define a list of Expert Advisors. We will define a budget whereby advisors can be compensated for publishing professional opinions after each product release.

# EDEN Release Schedule

We divide our 20 months roadmap in 4x releases as follow: 

1.  Data Protection Release (Alpha-1)
2.  Data Packaging Release (Alpha-2)
3.  Authorship Transfer Release (Alpha-3)
4.  **Storyteller MVP Release (Beta-1)**

Each release provides value to our targeted user-base. With each release, we will integrate real-world operational data with EDEN. The diagram below illustrates a product's story and traceability by connecting together documents from multiple supply-chain participants. 
![EDEN Sample Product Story](https://library.edenprotocol.io/ipfs/QmNP1E5jFASqa83rFUS4earJH4fKCy76KMG8tavFHKZYgh?filename=EDEN%20Data.png)
[(click here for an animated video version)](https://library.edenprotocol.io/ipfs/QmdWkNP7M17afY89tFxqBRGcwnX6XVqR4utVrFUxrcBubC?filename=EDEN%20Story%20Diagram.mov)

# EDEN Core Team

Below is a team composed of both industry and technology talent; we believe a team of no more than 10 individuals is ideal for the success of our project.

1.  Project Manager (Sarah)
2.  Architecture and Ecosystem (Christian)
3.  Software Engineering and Design (David)
4.  Software Development (James?, Joshua?)
5.  Quality Assurance (James?, Joshua?)
6.  Industry Analyst (Mitchell)
7.  Early Adopter Support (Joanna)
8.  Marketing & Business Development (TBD)
9.  Integration Services and Tech Support (Christian)

# EDEN Advisor Team

Our advisors are selected to provide thought-leadership in their areas of expertise. A reasonable compensation per professional opinion published is sought for up to 10x publications. Each opinion should be of blog-length.

1.  Agricultural Technology (Reggie)
2.  Ethical Data and IP (Dale & Jeffrey)
3.  Blockchain and Web3 (Elijah)
4.  Supply Chain Management (Evianne)
5.  Medicinal Research (Dr. Janice Knox)

# EDEN Roadmap

Ongoing throughout the roadmap below are early adopter promotion, real-world data integration services, presentation at conferences, and general EDEN protocol business development activities. Deliverables and work products from these activities will be documented as part of upcoming detailed project plans.

The roadmap lists specific major deliverables for each work-sprint as requested by the Filecoin Foundation for financing planning and funds release purposes.

## Data Protection (Release Alpha-I)
This 5-month long Epic will provide an operational implementation of all protocols required for users to _claim ownership_ of their data. This release implements _proof-of-existence_ using the underlying [Metatron](https://cryptotechguru.github.io/metatron/) functionality. 

Data protection is an important first step towards the realization of EDEN. Supply chain data producers are typically reluctant to "share" product data because of the fear of losing control of the information. The EDEN Data Protection release enables a user to digitally claim _authorship right_ over a specific document and its future revisions.


| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Metatron Code Cleanup and Preparation  |
| 2      | Data Protection Requirements Documentation | Development Environment Toolchain      |
| 3      | Keys and Wallet Management Requirements    | Data Protection FE & BE Development    |
| 4      | Release Criteria and API Requirements      | Keys and Wallet Management Development |
| 5      | Quality Assurance and Release Report       | Launch Data Protection Functionality   |

## Data Package (Release Alpha-II)
Following the Alpha-I release, we now aim to make the protected data available to others. This 5-months long Epic will provide an operational implementation of all protocols required for users to _package data_ in non-fungible tokens (NFT) recognizable on other networks and/or to _catalog data_ in a *ChainLink* Oracle for consumption by 3rd party systems.

Note that the Data Package functionality could become much more complex in future releases. Our initial NFTs will provide basic "data envelope" functionality (ie: public meta-data with private content only visible to key-holder).

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | NFT Portability Best Practices Report  |
| 2      | Data Packaging Requirements Documentation  | ChainLink Oracle Integration Design    |
| 3      | NFT Portability and Oracle Requirements    | Data Packaging FE & BE Development     |
| 4      | Release Criteria and API Requirements      | NFT Portability and Oracle Development |
| 5      | Quality Assurance and Release Report       | Launch Data Packaging Functionality    |

## Authorship Transfer (Release Alpha-III)

This 5-months long Epic will provide an operational implementation of all protocols required for users to _transfer data authorship rights_ to another user. Note that data authorship rights is separate from rights to view the content of a secured data package (NFT) or rights to access the data oracle. 

_Authorship rights_ transfers control of future amendments or retraction of the data from the network. 

In the current Metatron implementation, transfer of authorship rights is done on the _Tesseract_ blockchain. This Epic will require integration with the *Filecoin* blockchain. This will continue to deepen our integration with the vast IPFS + ChainLink + Filecoin ecosystem.

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Current Metatron "send" Code Cleanup   |
| 2      | Data Transfer Requirements Documentation   | Filecoin Blockchain Integration Design |
| 3      | Filecoin Keys and Wallet Requirements      | Data Transfer FE & BE Development      |
| 4      | Release Criteria and API Requirements      | Filecoin Keys and Wallet Integration   |
| 5      | Quality Assurance and Release Report       | Launch Data Authorship Transfer        |

## Storyteller MVP (Release Beta-1)

This 5-months long Epic will provide our first _minimal viable product_ (MVP) with the launch of our _storyteller interface_. 

The storyteller functionality will require the creation of three new semantically purposeful Metatron data types: 
1. Claim: Allows a user to _data protect_ any claim about a specific product or batch of product. (ex: "Batch 1234 was grown using organic farming practices.")
2. Evidence: Allows a user to associate a _data package_ as being _evidence_ to a _claim_. (ex: "Soil report, chemical analysis report, etc.)
3. Story: Allows a user to create a collection of _claims_ and _stories_. ("We have the **best terroir**, we use **less water**, and all our products are 100% **organic farmed**").

Valuation of supply chain data will greatly increase as we _associate_ data semantically with other claims, evidence, and stories. These data types will facilitate "linking together" our evidenced product stories for consumers, regulators, business partners, etc.

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Current Metatron Data Types Cleanup    |
| 2      | Storyteller Requirements Documentation     | New Data Types: Claim, Evidence, Story |
| 3      | Data Association Requirements              | Storyteller FE & BE Development        |
| 4      | Release Criteria and API Requirements      | Evidence Data Functionality Development|
| 5      | Quality Assurance and Release Report       | Launch Storyteller MVP                 |

