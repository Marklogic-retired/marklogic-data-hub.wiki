# Data Hub Framework Entity Modeling Workbench

## Context

Today in most organizations the context of critical business/mission data—its meaning—is stored in SharePoint or Excel or a labyrinthine ERD printout in some DBA’s cube—everywhere (and nowhere) except for in the database where the data is managed. Capturing and making sense of this context within one database is difficult. Across databases can be impossible.

Take the seemingly simple example of a *customer*: What does a “Customer” mean? What are its defining attributes? Who made this determination and how has that changed over time? How are customers related to other things that are important to my business or mission? Which systems can generate customers and in what forms? How do I represent customers to my applications? How many customers do I know about? Which ones don’t adhere to the rules of my business?

Answering these questions typically involves complex point-to-point integration to bridge different representations of the data and different interpretations of its meaning. This is brittle and expensive in today’s environment, dominated by relational databases.

> “It’s surprising how much the structure of a structured database contributes to its complexity.”

By using MarkLogic as a central hub to aggregate data and provide a common understanding of how the data is represented, it’s possible to provide better answers, even in the face of inevitable changes to the models or downstream consumers.

### MarkLogic 9

MarkLogic 9 introduces a formal way to define business entities and apply those definitions to transform, index, and query them. An **entity type model** (or,  *model*) is a set of assertions about data, the rules governing it, and the context around it. In MarkLogic 9.0-1, Entity Services provides a small, core model vocabulary to describe entities (nouns), their properties (adjectives), and the relationships among entities (verbs), for example “A Customer purchases a Product”. Models in MarkLogic are stored as triples. Triples provide a convenient and extensible way to build up graphs of related assertions, using the built-in vocabulary or one’s own. Developers can use SPARQL to query the model.

Entity Services also provides a model descriptor document that users (or tools) can use to specify a model as JSON or XML. Under the covers, Entity Services (via a built-in TDE template) projects this into triples in the triple index.

Editing triples by hand is cumbersome and error prone. Editing the JSON or XML descriptor is easier, but is still perceived as a development task.

This document proposes a **GUI for viewing and editing entity type models**. This will be the “friendly face” of Entity Services making it easier to use MarkLogic without having to dig into code, but also to convey the value that Entity Services brings to Data Integration with MarkLogic. The intent isn’t to do everything one might describe with OWL in Protégé or TopBraid, but rather to provide a quick and easy on-ramp to accomplish the basics of entity type modeling for actual implementations or demos. Moreover, a visual ERD provides a familiar metaphor: “I’ve seen one of those visualizations before to describe data. I understand the information it conveys (even though I don’t really understand the nitty-gritty of MarkLogic or non-relational data modeling) and it looks easy. My Data Architect could start using this today.”

Longer term, visual entity type modeling is part of a larger workflow that we want to enable via UI. This includes,

  * Data Discovery and Mapping: Slice and dice data loaded “as-is” to discover a model.
    - Discover the latent schema over a collection of likely similar documents. Identify outliers.
    - Automatically generate an entity type model of source data.
    - Map a source model to a (canonical) entity type model.
  * Reporting and Data Quality: Allow business users to interact with data in the language of the model, not necessarily how it’s physically represented in the database.
    - Canned queries that a business analyst can parameterize.
    - Intelligent output display based on the model, such as navigation via links across entities, masking/redaction.
    - Form-based updates
    - Referentially consistent subsets

### Data Hub

The [Data Hub](https://github.com/marklogic/marklogic-data-hub) is a production-ready framework for building data integration applications in MarkLogic. A “hub” is an architecture that copies data to a central location and provides a harmonized view, according a (or many) canonical model. The Hub framework is a reference implementation of this architecture. It is a web-based application that orchestrates data loading, preparation, and dissemination via web services. Users define business entities and for each entity type a data flow that transforms raw source data into a canonical representation. In its current implementation, the Data Hub does not have a facility to describe those canonical representations other than in the custom, user-defined transformation code that materializes canonical instances from upstream sources. This is where Entity Services comes in…

In the next version of the Hub, users will describe their entities with an Entity Services model. The Hub will use the Entity Services APIs to generate transformation code for flow processing. The visual modeling workbench will fit into the context of the Hub UI, allowing users to view and edit their entity type models that drive other aspects of the hub.


## User Stories

### Data Architect
As a data architect, I want to

  * View a visual representation of related entities and their properties so I can understand my entity model without having to write any code
  * Manage multiple models independently so that I can group things logically together and work with smaller chunks (e.g. Finance or Manufacturing)
    - Models are grouped by graph (collection). The UI should be able to load these separately.
    - Allow referencing entities outside of the current working set in relationships.
    - For each entity type capture
      - Name: Unique identifier. Must be a valid IRI part (for use in collection/graph name)
      - Base URI (optional)
      - Version: Defaults to `0.0.1` (semver)
      - Description (optional)
  * Create or update *entities* and their descriptive metadata so I can identify the specific concepts in my model
    - Name: Unique identifier for instance. Must be a valid IRI part.
    - Title (optional): Human readable short text identifier. Must be unique. Defaults to `ID`.
    - Description (optional): Long text information
  * Delete an entity
    - Delete a single version or all versions (see versioning stories below)
    - Warn me so I don’t do irreparable damage
    - Warn me if there are dependent relationships. Allow forcible deletion of a dependent entity. Prune those relationships cleanly.
  * Rearrange the layout to avoid overlapping nodes or edges, preferably automatically, so I can have a visual representation that makes sense to me, for example with my `Customer` entity at the top of the workspace.
    - Persist UI changes across sessions per user irrespective of the underlying model. Fallback to something sensible if they become out of synch.
  * Add or update *properties* associated with entities so that I can identify specific aspects of the concepts.
    - For each property capture
      - Name: Unique identifier. Valid QName.
      - Label (optional) Defaults to name
      - Description (optional)
      - Data type: XSD data types, Array of XSD types (one-to-many containment), IRI
      - Cardinality: Zero or one, exactly one, zero or more. Defaults to exactly one.
  * View and update entity properties as a grid to make it easier to scan and bulk update.
  * Add an entity or entities and its properties by providing an example instance so that I can start with the data I already have, rather than a blank slate.
    - Infer property definitions from child elements, element-attributes, or properties
    - Default arrays of primitives to one-to-many containment, arrays of objects as one-to-many related entities

            {
              "tags": ["priority", "in-progress"], ⬅︎ Array<string>
              "items": [
                {                                  ⬅︎ $ref: Product
                  "product": { … },
                  "quantity": 100
                }
              ]
            }

    - Pick or drag and drop from local file system or from a MarkLogic database accessible from the host running by URI, collection, or query. (Pick the first document from collection or query.)
    - JSON or XML
  * Link entities to each other so that I can represent relationships between them
    - Predicate identifier: Pick from an existing list or create a new one
    - Cardinality
      + Many-to-many
      + One-to-many
      + One-to-one
      + Inverse: Specify whether a relationship can be inverted and what the inverse means (e.g. a Person owns a Car and a Car is owned by a Person)
  * Persist an entire entity type model so that it’s accessible to other applications
    - Defaults to content database associated with the parent Hub project
  * Version an entity type to reflect backward-incompatible changes in the meaning of a concept.
    - Create a new version of an entity based on a current version in order to capture breaking changes to the meaning of the entity.
    - List versions of an entity
    - Show diffs between two versions *\[MAY]*
  * Evolve related entity type definitions at different rates to reflect real-world concepts and to avoid having to rev dependent entities each time a dependency is updated.

    > For example, given the two entities Policy and Memeber, Policy version 8.1.1 declares a dependency on Member version 1.\*. Member version 1.3.5 declares a dependency on Policy version 8.\*. Subsequently, Member version 1.3.5 updates to major version 2.0.0, but still depends on Policy version 8.*, which doesn’t change as quickly.

    - When creating a relationship, select an explicit version of the target entity.

### Hub Framework Developer
As a MarkLogic employee/contractor building the Data Hub framework, I want to
  * Integrate the workbench into the look and feel of the broader Hub UI.
  * Not open up any new security holes (e.g. XSS, CSRF, injection).
  * Have a clean separation of front-end and back-end concerns with well defined REST APIs and payloads between them.

## Potential Future Enhancements
* Visual Query Builder: Allow Business Analysts to build queries based on the entity type model.
* Mapping between models: Drag and drop mapping between related entities or properties.
  - Specify relationship meaning (predicate)
  - Build translation logic, e.g. date parsing, merge-split, value translation/look-up, etc.
* Subclasses: Visually designate “is a” subclass-superclass relationships (“Customer is a Party”)
* ValueSets: Manage enumerations or hierarchies and constrain property values to a specific instance
* Latent model discovery and visualization: Calculate an “aggregate” schema based on similarities among a sample of instance documents.
* Instance browser and editor: Mostly a tool for Data Architects to validate models and assess instance data quality/fit.
