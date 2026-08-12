# Software Design and Engineering Enhancement Narrative

## Artifact Description

The chosen artifact is the Grazioso Salvare Dashboard originally developed as Project Two in CS 340: Advanced Programming Concepts. It consists of two primary components: a reusable Python module (`CRUD_Python_Module.py` / `AnimalShelter` class) that implements Create, Read, Update, and Delete operations against a MongoDB collection of animal-shelter records, and a Jupyter notebook (`ProjectTwoDashboard.ipynb`) that builds an interactive Dash web application. The dashboard features radio-button filters for rescue types, a data table of matching animals, a pie chart of breeds, and a geographical map of locations.

This artifact was created during the CS 340 term (approximately Spring 2026). The original design already demonstrated basic separation of concerns (data-access module separate from presentation), but the module lacked robust error handling, logging, type hints, comprehensive documentation, and automated tests. Connection management was rudimentary, and the overall structure, while functional, did not yet meet production-grade software-engineering standards.

## Justification for Inclusion and Skills Demonstrated

I selected this artifact for the Software Design and Engineering category because it offered a clear opportunity to elevate a working but limited implementation into a more maintainable, testable, and professionally engineered solution while preserving the public interface that the dashboard already depends on. The enhancements demonstrate the following specific skills:

- Modular architecture and separation of concerns (MVC-style layering)
- Defensive programming with custom exceptions and input validation
- Resource management via context managers
- Comprehensive logging for observability
- Type hints and improved docstrings for maintainability
- Unit testing with pytest/unittest that isolates the data layer
- Explicit design trade-offs (backward compatibility of the public API versus internal structural improvement)

These skills directly support Course Outcomes 2, 3, 4, and 5. Outcome 2 is met through clear, professional documentation and the accompanying code-review video. Outcomes 3 and 4 are met by evaluating and improving the design using industry practices and tools. Outcome 5 is advanced by treating every public method as a security boundary and by ensuring connections are managed safely.

The enhancement improved the artifact by making the data-access layer safer, more observable, and easier for future developers (or teammates) to extend. The dashboard continues to function without any changes to its callbacks, illustrating that good software engineering can be applied incrementally without breaking existing consumers.

## Reflection on the Enhancement Process

Working on this category taught me that “working code” is only the starting point. The original module performed its CRUD duties, yet it would have been difficult for another developer to diagnose failures, understand expected inputs, or safely reuse the class in a different context. Introducing context managers forced me to think carefully about resource lifetimes. Adding structured logging and custom exception hierarchies made failure modes explicit. Writing unit tests that do not require a live MongoDB instance required me to separate pure validation logic from side-effecting database calls—an architectural discipline I will carry into every future project.

Challenges included balancing the desire for a clean internal redesign against the requirement to keep the existing public method signatures intact so that the Dash notebook continued to work unchanged. I resolved this by treating the public API as a contract and confining improvements to the implementation. Feedback from earlier milestones and the Module One plan guided the prioritization of logging, testing, and validation.

The completed enhancements fully or partially meet Outcomes 2–5. Outcome 1 (collaborative environments) is supported indirectly through the modularity and testability that make the code more approachable for team members. The work is ready for inclusion in the ePortfolio alongside the Algorithms and Databases enhancements that build on the same improved foundation.

## References

Southern New Hampshire University. (n.d.). CS 499 course materials, Module One Enhancement Plan, and prior journals.  
Original Grazioso Salvare Dashboard artifacts from CS 340: https://github.com/nothingmakes-sense/CS340  

Python Software Foundation. (n.d.). contextlib — Utilities for with-statement contexts. https://docs.python.org/3/library/contextlib.html  
Python Software Foundation. (n.d.). logging — Logging facility for Python. https://docs.python.org/3/library/logging.html  
Python Software Foundation. (n.d.). unittest / pytest documentation.
