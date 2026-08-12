# Algorithms and Data Structures Enhancement Narrative

## Artifact Description

The chosen artifact is the Grazioso Salvare Dashboard originally developed as Project Two in CS 340: Advanced Programming Concepts. It consists of two primary components: a reusable Python module that implements an AnimalShelter class providing Create, Read, Update, and Delete operations against a MongoDB collection of animal-shelter records; and a Jupyter notebook that builds an interactive Dash web application. The dashboard features UI elements for filtering rescue types, a datatable of matching animals, a pie chart of breeds, and a geographical map of locations. The original implementation performed each filter change by requerying the entire DB.

## Justification and Skills Demonstrated

I selected this artifact for the Algorithms and Data Structures category because its filtering and data-processing logic clearly illustrates how choices affect performance. The original design re-executed a full DB query on every change and transferred complete documents, even though the UI only needed a subset of fields. By documenting precise query response times for both the original and enhanced versions of the same artifact, I can demonstrate improvements in principles such as server-side data aggregation, memoization, reduced data movement, and testing. The artifact was improved by extending the already-enhanced AnimalShelter class with a fully validated aggregate() method and by creating a new dashboard_filters.py module that implements the complete caching layer. The public callback signature remains unchanged, so the existing Dash layout continues to work while the underlying algorithm is substantially more efficient. Unit tests verify cache-miss versus cache-hit behavior, pipeline construction for every rescue type, and validation paths.

In Module One, I planned that the Algorithms and Data Structures enhancement would primarily address Outcome 3 and Outcome 4, and the completed work meets those targets. The decision to retain the original public interface while replacing the internal query path with a cached aggregation pipeline is an explicit design trade-off: backward compatibility versus performance. The choice of a bounded LRU cache versus an unbounded dictionary also reflects a deliberate trade-off between memory consumption and hit rate. The implementation employs two well-established tools: lru_cache for memorization and MongoDB’s aggregation framework for server-side processing. The unit tests demonstrate the ability to test code behavior under controlled conditions.

Enhancing the filtering logic taught me several lessons about thinking in a real application context. First, I learned that the most expensive operation is often not the most complex, but the repeated execution under interactive load. Introducing a cache forced me to reason carefully about design and about cache invalidation. Second, moving the client-side query to a server-side aggregation pipeline shows the value of pushing work closer to the data.

References

Southern New Hampshire University. (n.d.). Course materials, Module One Enhancement Plan, and prior journals for CS 499. Original Grazioso Salvare Dashboard artifacts from CS 340. https://github.com/nothingmakes-sense/CS340

Python Software Foundation. (n.d.). functools — Higher-order functions and operations on callable objects. https://docs.python.org/3/library/functools.html

MongoDB, Inc. (n.d.). Aggregation pipeline. https://www.mongodb.com/docs/manual/core/aggregation-pipeline/ 