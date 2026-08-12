# Professional Self-Assessment

**Kasra Pratt**  
Bachelor of Science in Computer Science  
Southern New Hampshire University  
CS 499 Capstone – August 2026

## Introduction

Completing the Computer Science program at Southern New Hampshire University and developing this ePortfolio has been a transformative experience that has solidified my technical foundation, sharpened my professional judgment, and prepared me to contribute immediately as a full-stack or data-focused software engineer. Over approximately 18 months of study, I progressed from foundational programming concepts to designing, optimizing, and securing real-world systems. The process of selecting, analyzing, enhancing, and documenting artifacts for this portfolio forced me to move beyond “getting the code to work” and into the mindset of a professional who must balance performance, maintainability, security, and clear communication with stakeholders.

This self-assessment serves as the formal introduction to my ePortfolio. It quantifies the skills I bring, illustrates how the enhanced Grazioso Salvare Dashboard and supporting coursework demonstrate competence across all five program outcomes, and positions me for roles that value clean architecture, efficient data handling, and a proactive security mindset.

## Strengths Demonstrated Through Coursework and the ePortfolio

### Collaborating in a Team Environment (Outcome 1)
Throughout the program I practiced collaborative development practices even in individual projects by writing code that other developers could easily understand, extend, and test. In CS 340 I deliberately separated the AnimalShelter data-access module from the Dash presentation layer so that a teammate could own the UI while another owned the data layer. Unit tests I added during the CS 499 enhancements further support collaboration by providing an executable specification of expected behavior. The narratives and code-review video in this portfolio are written for a peer or manager audience, demonstrating my ability to communicate design decisions so that diverse stakeholders can support organizational decision-making.

### Communicating with Stakeholders (Outcome 2)
Every enhancement narrative, the code-review walkthrough, and this self-assessment itself are deliberate exercises in professional communication. I learned to explain technical trade-offs (for example, bounded LRU cache versus unbounded dictionary, or server-side aggregation versus client-side filtering) in language that is precise yet accessible. The original CS 340 reflection already showed an ability to connect technical work to business value—helping Grazioso Salvare staff locate suitable rescue animals faster. The CS 499 materials expand that skill by documenting measurable improvements in query latency and by mapping each change to explicit program outcomes.

### Data Structures and Algorithms (Outcome 3)
In the Algorithms and Data Structures enhancement I replaced repeated full-collection scans with MongoDB aggregation pipelines and an LRU-cached filter layer. This required careful analysis of time complexity under interactive load, explicit design trade-offs (backward-compatible public interface versus internal performance rewrite), and empirical measurement of cache-hit versus cache-miss behavior. Earlier coursework in CS 260 and projects such as CornerGrocer (C++) reinforced the same principles of choosing appropriate structures and documenting asymptotic behavior. The enhanced dashboard now demonstrates that I can identify performance bottlenecks and apply both classical algorithmic techniques and modern database features to solve them.

### Software Engineering and Databases (Outcomes 3 & 4)
The Databases enhancement transformed a thin CRUD wrapper into a production-oriented data-access component. I introduced configurable connection parameters, context-manager resource management, projection support, compound indexes aligned with actual query patterns, and schema validation. Unit tests that run without a live MongoDB instance illustrate the separation of validation logic from side-effecting database calls. These changes, together with the modular architecture refinements planned for the Software Design and Engineering category, show proficiency with industry tools (PyMongo, pytest/unittest, Dash, MongoDB aggregation framework) and the ability to deliver solutions that provide measurable value.

### Security Mindset (Outcome 5)
From CS 405 Secure Coding onward I have treated every public interface as a potential attack surface. In the AnimalShelter module I added rigorous input validation, parameterized queries, connection timeouts, and least-privilege connection handling. The same defensive posture appears in the aggregation pipelines (which never construct queries from raw user strings) and in the decision to keep the original public method signatures so that existing clients cannot accidentally introduce unsafe call patterns. The ePortfolio itself is hosted on GitHub Pages with clear separation of original versus enhanced artifacts, making the evolution of the code auditable.

## How the Artifacts Fit Together

The single primary artifact—the Grazioso Salvare Dashboard originally developed in CS 340—was enhanced across all three required categories:

- **Software Design and Engineering**: Improved modularity, error handling, logging, type hints, and test coverage while preserving the public API.
- **Algorithms and Data Structures**: Introduction of server-side aggregation and an LRU caching layer that dramatically reduces repeated database work under interactive load.
- **Databases**: Production-grade connection management, indexes, projections, and schema validation.

Supporting repositories (CornerGrocer, CS 350 thermostat project, earlier CRUD modules, and exploratory full-stack work) provide additional evidence of breadth. Together they illustrate a consistent trajectory: start with a working solution, measure its limitations, apply well-founded techniques, document the trade-offs, and leave the code more maintainable and secure than I found it.

## Career Readiness

My goal is a full-stack or data-engineering role in which I can own features end-to-end—from efficient data access and algorithmic processing to clear, secure APIs and usable interfaces. The skills demonstrated in this ePortfolio—performance-conscious design, defensive coding, modular architecture, and professional communication—directly map to the expectations of such roles. Completing the enhancements under realistic constraints (preserving existing interfaces, writing tests that do not require live infrastructure, documenting measurable improvements) has given me confidence that I can enter the workplace ready to deliver value while continuing to learn.

I invite reviewers, employers, and peers to explore the original and enhanced artifacts, the accompanying narratives, and the code-review video. The work quantifies the growth I have achieved and the professional standards I now hold myself to.

— Kasra Pratt  
August 2026
