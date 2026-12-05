# Hobby Report: From a Simple API Script to an Automated Data Ecosystem

## 1. Introduction: The Spark

My coding journey began in 2022 after watching a YouTube Short demonstrating how to fetch real-time coordinates from the International Space Station (ISS) API using Python. What started as copying a basic script quickly turned into a curiosity-driven hobby. 

Rather than stopping at raw latitude and longitude numbers, I wanted to give that data context—leading me down a multi-year path of connecting APIs, building web applications, managing databases, and automating workflows.

## 2. Project Evolution & Technical Milestones

### Phase 1: Geolocation, Web Scraping, and Web Integration (2022–2023)

To make the ISS coordinates meaningful, I expanded the initial script step-by-step. I started with **reverse geocoding**, integrating libraries and APIs to translate raw coordinates into recognizable cities, countries, continents, or oceans. After learning **web scraping**, I programmed the script to automatically pull summary information from Wikipedia whenever the ISS passed over a known location, alongside fetching live weather patterns for those exact coordinates.

For **web deployment**, I used **Flask** to wrap backend Python and JavaScript code into a functional web interface, turning terminal outputs into a visual webpage. About a year into the project, I also set up a **GitHub** account for version control to track updates, manage changes, and document my growing codebase.

### Phase 2: Parallel Experiments & Visual Data (2023–2026)

Alongside the ISS tracker, I built smaller sandbox projects to test different programming concepts. I continuously modified a random Pokémon generator (**PokeAPI Generator**) that pulls creature stats and basic lore via the PokeAPI. 

Earlier this year, I also planned to adapt a **Collatz Conjecture** sequence generator into a web app to explore mathematical patterns, while upgrading my ISS project to pull **NASA satellite snapshots** corresponding to the station's live coordinates.

### Phase 3: Systems Integration & CRM Simulation (Current)

Recently, I merged these separate hobby projects into a single interconnected ecosystem to explore how Customer Relationship Management (CRM) systems and databases operate in the real world. I store logged ISS coordinates in an **SQL database** and feed PokeAPI data into **HubSpot**, treating individual Pokémon as "products" complete with their stats as product descriptions.

By pairing SQL coordinates with HubSpot entries, I assign real-world locations to each Pokémon—simulating either wild "sightings" or global shipping destinations. To keep the system running hands-free, I configured **GitHub Actions** to automatically trigger my Pokémon and ISS Flask scripts at random intervals, continuously populating and pairing records in the database without manual input.

## 3. Core Skills Developed

Through self-directed experimentation, I gained hands-on experience across the full software development stack:

* **Languages & Frameworks:** Python, SQL, HTML/CSS/JavaScript, Flask
* **Data & APIs:** REST API integration (ISS, PokeAPI, NASA, Weather), reverse geocoding, web scraping
* **DevOps & Enterprise Tools:** Git/GitHub version control, automated workflows (GitHub Actions), relational databases, and CRM architecture (HubSpot)

## 4. Future Roadmap

My next immediate goal is to bridge my mathematical experiments with my CRM simulation. I plan to implement the erratic, unpredictable sequences of the **Collatz Conjecture** to dictate how Pokémon locations shift over time—using the algorithm to simulate either erratic wild migration patterns or complex supply-chain logistics as they are logged as products in HubSpot.
