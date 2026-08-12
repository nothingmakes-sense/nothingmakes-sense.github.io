# Kasra Pratt — Computer Science ePortfolio

**Bachelor of Science in Computer Science**  
Southern New Hampshire University · CS 499 Capstone · August 2026

---

## Professional Self-Assessment

[Read the full Professional Self-Assessment](self_assessment.md)

This self-assessment introduces my skills, growth through the program, and how the artifacts in this portfolio demonstrate competence across all five Computer Science program outcomes. It also outlines my career readiness for full-stack and data-focused software engineering roles.

---

## Code Review

**Informal Code Review Video**

[View the full video on YouTube](https://youtu.be/Kq3mkeAx6zE)

> The code review addresses existing features of the Grazioso Salvare Dashboard, targets for improvement in structure/logic/efficiency/security/testing, and the specific enhancements planned for each category with explicit mapping to the five course outcomes.

---

## Primary Artifact: Grazioso Salvare Dashboard (CS 340)

**Original Project Repository:** [https://github.com/nothingmakes-sense/CS340](https://github.com/nothingmakes-sense/CS340)

The Grazioso Salvare Dashboard is an interactive Dash application that allows animal-rescue staff to filter shelter records by rescue type, breed, sex, and age, then view matching animals in a data table, breed distribution pie chart, and geographic map. It is backed by a reusable Python `AnimalShelter` class that performs CRUD operations against MongoDB.

### Original vs. Enhanced

| Component | Original | Enhanced |
|-----------|----------|----------|
| Data Access | Basic CRUD | Context managers, validation, indexes, projections, aggregation, logging, tests |
| Filtering / Algorithms | Full-collection re-query on every filter change | Server-side aggregation pipelines + LRU cache |
| Architecture | Functional separation | Strengthened modularity, type hints, error handling, documentation |

---

## Enhancement Narratives

### 1. Software Design and Engineering
[Narrative](software_design_narrative.md)

Improvements focused on maintainability, observability, testing, and defensive design while preserving the public API so existing Dash callbacks continue to work.

### 2. Algorithms and Data Structures
[Narrative](algorithms_narrative.md)

Replaced repeated full-collection scans with MongoDB aggregation pipelines and an LRU-cached filter layer. Documented performance trade-offs and added unit tests for cache behavior and pipeline construction.

### 3. Databases
[Narrative](databases_narrative.md)

Elevated the AnimalShelter module with production-grade connection management, compound indexes aligned to query patterns, result projections, schema validation, and tests that do not require a live database.

---

## Supporting Artifacts & Additional Work

- [CS 340 Grazioso Salvare Dashboard](https://github.com/nothingmakes-sense/CS340) — primary enhanced artifact  
- [CornerGrocer (C++)](https://github.com/nothingmakes-sense/CornerGrocer) — earlier data-structures practice  
- [CS 350 Thermostat / Emerging Systems](https://github.com/nothingmakes-sense/CS350)  
- Additional repositories available on my [GitHub profile](https://github.com/nothingmakes-sense)

---

## Course Outcomes Addressed

1. **Collaborative environments** — modular, well-documented, testable code that supports team decision-making  
2. **Professional communication** — narratives, self-assessment, and code-review video adapted to peer/manager audiences  
3. **Algorithmic design & trade-offs** — performance analysis, caching strategies, aggregation pipelines  
4. **Techniques, skills & tools** — PyMongo, Dash, pytest/unittest, logging, context managers, MongoDB indexes & aggregation  
5. **Security mindset** — input validation, safe connection handling, least-privilege patterns, treating public methods as boundaries  

---

*This ePortfolio is presented via GitHub Pages to provide a clear, navigable, professional view of original and enhanced work. All technical files (original and enhanced code) are linked from the repositories above or available for download from the course submission.*
