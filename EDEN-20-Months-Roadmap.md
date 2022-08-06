This is a draft document for planning and collaboration purposes.

# GOAL: To release a suite of public protocols and reference implementation enabling _decentralized product supply chain traceability_. 

Our users promote and differentiate their products by _telling the product's story_ from their unique perspective within the supply chain. The protocol facilitates association of documented *evidence* to product *claims* that compose a particular *story*. Stories of stories bring together each supply chain participant's added value as the product evolves towards the end-consumer. Consumer feedback can become part of the story, providing a much needed feedback and communication channel between providers and consumers.

## Planning the Ethical Data Exchange Network

This is a first draft of a roadmap that will contain a list of deliverables spread over a period of 20 months. Each month-long _sprint_ will have a specific set of deliverables and will engage a team of up to 9 individuals forming the project's core team. 

Core team members will be expected to have 20+ hours of availability / week, with the majority of members operating at 35 hours / week. 

This plan will also define a list of Expert Advisors. We define a budget whereby advisors will be compensated for publishing a professional opinion at each project release. 

# EDEN Release Schedule

We divide our 20 months roadmap in 4x releases as follow: 

1.  Data Protection Release (Alpha-1)
2.  Data Packaging Release (Alpha-2)
3.  Data Transfer Release (Alpha-3)
4.  Storyteller MVP Release (Beta-1)

Each release provides value to our targeted user-base. Our requested budget includes financing to integrate real-world operations to EDEN throughout the roadmap program. Note that we benefit greatly from the existing _Metatron_ project.

# EDEN Core Team

Below is a team composed of both industry and technology talent; we believe a team of no more than 10 is ideal for the success of our project.

1.  Project Manager (Sarah)
2.  Architecture and IT Systems (Christian)
3.  Software Engineering and Design (David?)
4.  Software Developer (TBD)
5.  Quality Assurance (James?)
6.  Industry Analyst and User Representative (Mitchell)
7.  Early Adopters Support (Joanna)
8.  Business Development (Angela?)
9.  Integration Services and Tech Support (Christian)

# EDEN Advisor Team

Our advisors are selected to provide thought-leadership in their areas of expertise. A reasonable compensation per professional opinion published is sought for up to 10x publications. Each opinion should be of blog-length.

1.  Agricultural Technology
2.  Ethical Data
3.  Blockchain and Web3
4.  Supply Chain Management
5.  Medicinal Research

# EDEN Roadmap

Ongoing throughout the roadmap below are early adopter promotion, real-world data integration services, presentation at conferences, and general EDEN protocol business development activities. Deliverables and work products from these activities will be documented as part of upcoming detailed project plans.

## Data Protect Epic (Release Alpha-I)

This 5-months long Epic will provide an operational implementation of all protocols required for users to _claim ownership_ of their data. This release implements _proof-of-existence_ using the underling *Metatron* functionality.

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Metatron Code Cleanup and Preparation  |
| 2      | Data Protection Requirements Documentation | Development Environment Toolchain      |
| 3      | Keys and Wallet Management Requirements    | Data Protection FE & BE Development    |
| 4      | Release Criteria and API Requirements      | Keys and Wallet Management Development |
| 5      | Quality Assurance and Release Report       | Launch Data Protection Functionality   |

## Data Package Epic (Release Alpha-II)

This 5-months long Epic will provide an operational implementation of all protocols required for users to _package data_ in non-fungible tokens recognizable on other networks and/or _catalog data_ in a *ChainLink* Oracle. 

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Current Metatron "token" Code Cleanup  |
| 2      | Data Packaging Requirements Documentation  | ChainLink Oracle Integration Design    |
| 3      | NFT Portability and Oracle Requirements    | Data Packaging FE & BE Development     |
| 4      | Release Criteria and API Requirements      | NFT Portability and Oracle Development |
| 5      | Quality Assurance and Release Report       | Launch Data Packaging Functionality    |

## Data Authorship Transfer Epic (Release Alpha-III)

This 5-months long Epic will provide an operational implementation of all protocols required for users to _transfer data authorship rights_ to another user. Note that data authorship rights is _independent_ of rights to a data package (NFT). Data packages are used for delivery of data whereas _authorship_ transfer transfers control of future _data amendments_ or _data retraction_. 

In the current Metatron implementation, transfer of authorship rights is done on the _Tesseract_ blockchain. This Epic will require integration with the *Filecoin* blockchain. 

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Current Metatron "send" Code Cleanup   |
| 2      | Data Transfer Requirements Documentation   | Filecoin Blockchain Integration Design |
| 3      | Filecoin Keys and Wallet Requirements      | Data Transfer FE & BE Development      |
| 4      | Release Criteria and API Requirements      | Filecoin Keys and Wallet Integration   |
| 5      | Quality Assurance and Release Report       | Launch Data Authorship Transfer        |

## Storyteller MVP Epic (Release Beta-1)

This 5-months long Epic will provide our first _minimal viable product_ (MVP) by launching a _storyteller_ interface. 

The storyteller functionality will require the creation of three new semantically purposeful Metatron data types. 
1. Claim Data Type: Allows a user to _data protect_ a claim about a specific product or batch of product.
2. Evidence Data Type: Allows a user to associate a _data package_ as being _evidence_ to a _claim_.
3. Story Data Type: Allows a user to create a collection of _claims_ and _stories_.

Valuation of supply chain data will greatly increase as we _associate_ data with claims, evidence, and stories. These data types will facilitate "linking together" the story of a product.

| Sprint | Business Team Deliverable                  | Technical Team Deliverable             |
|--------|--------------------------------------------|----------------------------------------|
| 1      | Detailed Release Plan                      | Current Metatron Data Types Cleanup    |
| 2      | Storyteller Requirements Documentation     | New Data Types: Claim, Evidence, Story |
| 3      | Data Association Requirements              | Storyteller FE & BE Development        |
| 4      | Release Criteria and API Requirements      | Evidence Data Functionality Dev        |
| 5      | Quality Assurance and Release Report       | Launch Storyteller MVP                 |

