# 📚 SQL Bookstore Analysis — Product & Engagement Insights

## Overview
This project analyzes a relational database from a digital bookstore startup to generate **product, catalog, and user engagement insights** using SQL.  
The objective is to support **data-driven decision making** for the development of a potential new product in the digital reading market.

The analysis focuses on:
- Catalog composition and freshness  
- User engagement through ratings and written reviews  
- Publisher and author performance  
- Identification of highly engaged users  
- Data quality considerations for recommendation systems  

---

## Dataset Description
The database includes the following tables:

- **books** — book metadata (title, pages, publication date, author, publisher)
- **authors** — author information
- **publishers** — publishing houses
- **ratings** — numeric ratings given by users
- **reviews** — written text reviews by users

An Entity Relationship Diagram (ERD) is included in the repository under `assets/schema.png`.

---

## Key Analysis Sections

### 1. Catalog Freshness & Publication Trends
- Identified **819 books published after January 1st, 2000**
- Publication activity peaks between **1993 and 2007**
- Strong decline after 2008, with very limited recent publications
- Potential data completeness or catalog coverage limitations detected

**Business insight:**  
The current catalog may not accurately reflect recent publishing trends, which could limit its effectiveness for modern recommendation systems or discovery features.

---

### 2. Ratings & Reviews Analysis
- Average book rating is approximately **3.82**
- Most books have **very few written reviews**
- 44 books have a perfect 5.0 rating, but with fewer than **2 reviews on average**

**Business insight:**  
High ratings alone are weak signals without sufficient review volume. Increasing review density would significantly improve ranking quality and recommendation reliability.

---

### 3. Publishers & Authors Performance
- **Penguin Books** leads in number of titles with more than 50 pages
- Several publishers appear to be imprints of larger publishing groups
- **J.K. Rowling / Mary GrandPré** ranks highest among authors whose books have at least 50 ratings

**Business insight:**  
Publisher consolidation and author-level performance analysis can support strategic partnerships, catalog optimization, and marketing initiatives.

---

### 4. Power Users & Engagement Patterns
- Only **6 users** have rated more than 50 books
- These users write an average of **24 text reviews**
- **100% of users who rated books also left at least one review**

**Business insight:**  
The platform shows strong engagement among a very small group of power users, suggesting either early-stage adoption or participation barriers for the broader user base.

---

## Key Conclusions
- The dataset represents a **small but highly engaged ecosystem**
- Review density is low and should be actively incentivized
- Catalog freshness and coverage should be improved for future scalability
- Power users represent an opportunity for community-building and advocacy
- The data model is suitable for expansion into recommendation and personalization systems

---

## Tech Stack
- **SQL (PostgreSQL)**
- **Python**
  - pandas
  - SQLAlchemy
  - python-dotenv
- **Jupyter Notebook**

---

## Database Connection & Security
Database credentials are **not hardcoded** in the project.

Connections are handled via environment variables and SSL:

```bash
DB_USER=your_user
DB_PASSWORD=your_password
DB_HOST=your_host
DB_PORT=6432
DB_NAME=your_database