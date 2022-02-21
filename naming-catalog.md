# Name catalogue
A nomenclature when you need help naming things to develop a common vocabulary.

## Retrieving a resource
#### Provider
The provider is the implementation of an API used to access a resource you need to abstract the underlying storage mechanism, for example a ConfigurationProvider may load config values from a file, database, static values depending on the host application.

#### Repository
The repository is an absraction over a persistence layer, typically database access code.

## Creation
#### Factory
Creates object without exposing the creation logic to client and all the same common interface to create new type of object.

#### Builder
Construct's an complex object step by step and the final step will return the created and populated object.

#### Generator
Returns a value typically using an algorithm to produce a special value, for example password generator or unique key generator.

## Interacting with services
#### Facade
An object that provides a simplified interface, often used to consolidate 2 or more underlying components to produce a unified interface 

#### Wrapper
Encapsulates the functionality of another class or component, often seen as an implementation of the adapter pattern in cases where you want to provide a level of abstraction or more suitable interface to the underlying class or component.

#### Client
A class that initiates an interaction with an external resource, typically a web service, encapsulating the handling of a class and response along with required parsing or transformations.

#### Proxy
The Proxy provides a surrogate or place holder to provide access to an object, closely related to a wrapper or adapter but used in cases to control and manage access to the object they are protecting.

#### Gateway
An object that encapsulates access to an external system or resource.

#### Handler
Objects named a handler are typically responsible for receiving command or request and performing some processing, usually seen in CQRS implementations and message handling systems. Handlers usually have a one-to-one relationship with the commands or requests that invoke them. 

#### Service
A service provides a layer within an application for accessing various modules within the application. Typically services help define an application's boundaries, with services being used as the interface across the application boundaries.

## Application start up
#### Configurator
*Description coming soon*

#### Initializer
*Description coming soon*

#### Bootstrapper
*Description coming soon*

#### Resolver
*Description coming soon*

#### Loader
*Description coming soon*

## Behavioural
#### Formatter
*Description coming soon*

#### Transformer
*Description coming soon*

#### Decorator
*Description coming soon*

#### Determiner
*Description coming soon*

#### Validator
*Description coming soon*

#### Mapper
*Description coming soon*

#### Selector
*Description coming soon*

#### Reader
*Description coming soon*

#### Writer
*Description coming soon*

#### Parser
*Description coming soon*

#### Converter
*Description coming soon*

#### Encoder/Decoder
*Description coming soon*

#### Container
*Description coming soon*

#### Adapter
*Description coming soon*

#### Controller
*Description coming soon*

#### Mediator
*Description coming soon*

## Object collaboration

#### Coordinator
*Description coming soon*

#### Broadcaster
*Description coming soon*

#### Propagator
*Description coming soon*

#### Sender
*Description coming soon*

#### Dispatcher
*Description coming soon*

#### Observer
*Description coming soon*

#### Listener
*Description coming soon*

#### Subscriber
*Description coming soon*

#### Interceptor
*Description coming soon*

## Common Nouns
#### Context
*Description coming soon*

#### Helper 
*Description coming soon*
