# Databases Enhancement Narrative

## Artifact Description

The chosen artifact is the AnimalShelter data-access module developed for Project One of CS 340. It is a reusable Python class that supplies Create, Read, Update, and Delete operations against a MongoDB collection of animal-shelter records. The module was originally written during the CS 340 term and has remained the sole component responsible for the persistent-store relationship for every subsequent dashboard feature.

## Justification and Skills Demonstrated

I selected this artifact for the Databases category because it is the component that closely relates to the database skills: connection management, query construction, result projection, indexing strategy, and defensive handling of client input. The original implementation performed basic CRUD but offered no projection support, no explicit indexing, limited validation, and only rudimentary error handling.

The artifact was improved in several ways that target database best practises. First, the constructor now accepts host, port, database, and collection parameters, applies a configurable server-selection timeout, and immediately verifies connectivity with a ping. The class also implements the context manager protocol, so connections are released cleanly. Unit tests exercise the validation paths and the public interface contracts without requiring a live MongoDB instance. The original public method names remain unchanged, so existing Dash callbacks continue to function.

The completed work meets the targets set during module 1. The decision to retain the original public interface while adding index management, stronger validation, and connection hygiene is an explicit design trade-off. The addition of projections and indexes shows focus on reducing IO and improving latency. The unit tests show the ability to verify behavior under controlled conditions.

Enhancing this project has taught me a great deal. First, a thin CRUD wrapper can become a liability if it does not expose the database’s own efficiency tools. Adding those mechanisms forced me to reason carefully about which indexes actually match the application’s access patterns and about the storage-versus-latency trade-offs they introduce. Second, treating every public method as a security boundary made the module more robust against misuse. Third, the writing of tests that do not require a server show the separation of validation logic and side-effects of database-calls.

References

Southern New Hampshire University. (n.d.). Course materials, Module One Enhancement Plan, and prior journals for CS 499. Original Grazioso Salvare Dashboard artifacts from CS 340. https://github.com/nothingmakes-sense/CS340

MongoDB, Inc. (n.d.). Indexes. https://www.mongodb.com/docs/manual/indexes/

MongoDB, Inc. (n.d.). Projection. https://www.mongodb.com/docs/manual/tutorial/project-fields-from-query-results/

MongoDB, Inc. (n.d.). Aggregation pipeline. https://www.mongodb.com/docs/manual/core/aggregation-pipeline/

Python Software Foundation. (n.d.). unittest — Unit testing framework. https://docs.python.org/3/library/unittest.html 