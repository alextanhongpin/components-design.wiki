# Models

Model place a huge role in every **MV*** variations. They are responsible for managing and representing the behaviour of the application. In short, model does the majority of the business-work, and hence are called **Fat Model**.


### Domain-Specific Language

Before we start discussing about Models, let's talk about the root of all models - domain-specific language (DSL). According to Wikipedia,

>A domain-specific language is created specifically to solve problems in a particular domain and is not intended to be able to solve problems outside it (although it may be techically possible). In contrast, general-purpose languages are created to solve problems in many domains

In programming, the domain are the business model, and refers to the application that we are trying to build. Some examples of the business models include:

- domain-specific language for a taxi booking application (Uber, Grab Taxi)
- domain-specific language for a flight booking application (Skyscanner Flights)
- domain-specific language for a personal finance management application (Mint.com)
- domain-specific language for a room renting application (AirBnB)

The possibilities are endless. Before designing your Models, it is important to define a set of glossaries that you are going to use when trying to explain the Model to the stakeholders, designers, the engineers and salesperson.

### Designing a Model

### Naming a Model

+ Models belong to a certain domain
+ There can be several models in a domain
+ Domain-Specific-Language are different systems (ticketing app, flight app etc)
+ Define the Glossary clearly before starting development - all members should have a shared understanding of how to name a model
+ Models, (a.k.a. states/options/defaults) are the inputs that your component consumes.
+ Since there are many different names, we are defining the purpose for each here.
+ Models can be persisted in a database.
+ Models stored by the root component are called states.
+ Models that are obtained from the parent component are called props.
+ Components can have default models.
+ Children components should not have states.
+ Components can have nested components.
+ The parent component will contain the children component.
+ Components will initialize a default model (good defaults pattern) if no inputs are passed to them.
+ Example of good defaults are placeholder image, empty arrays, zero values or plain null object.
+ Model can consist of several data structures which needs to be respected.
+ Components should throw error when the models are invalid.
+ Models should have standardized schema.
+ Model keys should not be too specific.
+ Components accepts inputs and produces outputs.
+ Output will equal input in unmodified state.
+ Output are input models that has undergone transformation/mapping through user's Actions
+ Different Actions will cause the output to be different.
+ If the actions are incomplete (user clicks outside dropdown before selecting etc), the output will be equal to the last modified output
(InputFallback).
+ In some cases, the output can be reverted to the previous output (Undo)
+ Models should carry out validations for input/output.
+ Components can have restrictions to certain data fields too.
+ Restriction includes acceptsArrayOnly, acceptsIntOnly, minLength, maxLength, etc.
+ Components should obey the show, don't tell policy.
+ Tooltips, Hint are a good way of telling users what inputs are required.
+ Components should be descriptive - usage and example required inputs/produced outputs.
+ The flow of data from parent to children components are called data-flow.
+ There are several data flow patterns including two-way data-binding, unidirectional data-flow, redux and flux.
+ Models should be consistent so that logics can be shared. (e.g. for Pagination)
+ HMVC (Hierachical-Model-View-Controller) is a good way of controlling dependencies between components.
+ HMVC encourages composition over inheritance.
+ Components handles errors gracefully.
+ Components are dumb - they display data based on the models they received.
+ Models should be parsed before entering the components, not within. (Sharing components with different inputs will cause an issue)
+ Presentation components should handle empty inputs (by displaying placeholder)
+ Within a component, there is a state machine which handles conditionals (can also be extracted outside)
+ Components decides what to render based on the models.
+ Components can throw confirmation under certain circumstances.
+ E.g. User did not complete a required action,
+ User navigates to another page
+ User changes focus to another section or component
+ User wants to delete something
+ User aborts an incomplete action(editing, posting)
+ E.g. Models = isValidated, isEmpty, isLoaded
+ E.g. Actions = isInitialized, isInProgress, isCompleted
+ Models can be used to query the raw data, but the Controllers are responsible for returning the required fields
+ Models are responsible for the main CRUD, which will return the **raw(unprocessed) data**.
+ All business logic should be in the model
+ All business logic should be in the model!
+ If you need to change your business logic, you should not ened to modify your model or controller.
+ Model should not format the data
+ Model should have no knowledge of the controller or view.
+ Models can be expanded, but be careful of removing any fields. The change in models should not affect other parts of the applications

### Don'ts

+ Don't design Model based on the View, instead store every possible data you needed from the start, and only pick the fields you need for displaying in the View.
+ Model are responsible 


#### Handling empty states
+ Components are just a state machine - they render the views based on the models that are present.
+ Different states will affect the views that will be rendered. 
+ Treat component states like behaviours - when you are angry, your face will be red and you'll frown. When you are sad, you will cry and tears will flow.

### Factory Pattern
+ Suitable for handling different instances of a component (E.g. Button100, Button200, Button300, H1, H2, H3).
+ Decides what instances of a component to render dynamically. 
+ ButtonFactory produces Button100, Button200, Button300.

### State Machine
+ Decides what view to render based on the current model.
+ EmptyState -> Display placeholder
+ WithData -> Display content
+ WithALotOfData -> Show paginated content
