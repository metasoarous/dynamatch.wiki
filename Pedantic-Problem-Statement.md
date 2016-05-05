## Problem Statement

What is the simplest way to construct a function we can dynamically extend to respond differently to some specified class of input data?
In particular, how do we do this while maximizing flexibility in how we describe these classes of data, while maintaining semantic clarity with respect to building predictable, modular systems?

This library is an attempt to solve this problem through dynamically dispatched pattern matching functions.
Feel free to skip to [Usage](#usage).


### Clojure offerings: multimethods and protocols

Clojure offers us multimethods and protocols for doing extensible dynamic dispatch.
But these unfortunately fall short of our goal.

With multimethods, we can specify some function to compute a value on which to dispatch.
However, the problem here is that if we didn't create the multimethod, we have no sane ability to extend the semantics of the dispatch function.
However it dispatches, we have to live with it.

With protocols, we have the ability to define and consume abstract APIs for some set of behavior (protocols) and build implementations of these protocols for our own or existing types.
This is very powerful and meets a lot of our goals to some extent.
However, the problem is that we are limited to data for which these protocols have been implemented: records, types or reified objects.
This means we can't just throw any 'ol data at such a function; only data which has been wedged into one of the reificiations.
This falls short of our flexibility and extensibility; we'd like to extend functionality to _any_ data.


### Pattern matching

Programming languages such as Haskell, ML, Erlang & Elixer have been built around pattern matching (to various degrees).
The way in which they've built around pattern matching has greatly affected the style in which people tend to program in these languages.
In particular, in these languages we often find functions defined based on pattern matching of the structure of their arguments.
For an interesting talk about pattern matching in Clojure (as well as a history of how pattern matching evolved more generally), I'd direct you to [Pattern Matching in Clojure](https://www.youtube.com/watch?v=n7aE6k8o_BU), by Sean Johnson.

Pattern matching solves part of our problem here.
It particularly nails the problem of a flexible descriptive language around the class of data which should get matched.

However, functions defined via pattern matching generally can not be extended outside of the context in which they are created (to my knowledge; please correct me if I'm wrong).
This means they can't be used (as multimethods or protocols are) as a basis on which users of (e.g.) a library add to the behavior or capability of a system.


### Extending pattern matching functions

What if we could do this?
What if we could _add_ matches dynamically to a function which dispatches on pattern matches?

There is one major problem with this as I see it: clause order.
Modularity is predicated on being able to break a problem into sub-problems, and think of them as more or less independent.
This is difficult when order of execution matters in a non-trivial way.

Multimethods are more or less independent of the order in which methods are defined [see aside].
This is a part of what makes them so useful for defining extensible and modular systems.
By not having to worry about order, users of an API can generally extend a multimethod without having to worry about how it will affect the rest of the system.
That sort of an awkward thing to say, since it's really the fact that multimethods will only ever fire a default or a .
When you define a multimethod, you generally either expand the class of data on which the multimethod operates, or change the behavior from the default for some class of data.
As such, the order in which multimethods are added has no effect.
It's an interesting question to ask what properties are necessary and sufficient for this kind of modularity.
But it is certainly the case that if the order in which extensions are defined affects the behavior of the system, modularity must inherently be effected adversely, since you can't reason about the subsystems without considering their ordering within the greater system.

[aside: Keyword inheritance softens this statement, but only somewhat, since in general the semantics of what's happening are still clear]

However, multimethods still suffer from this problem, which is that you cannot extend the semantics of _how data is dispatched_.
And this tradeoff sort of makes sense.
For order not to matter, there have to be restrictions on the semantics of the manner in which we define classes.


### Partitionability

What we need is _partitionability_.

A function naturally partitions a class of data into subclasses based on the return values.
This partitionability is related to the order independence these semantics give us.

With _fully static_ pattern matching, statics remove some of the burden of thinking about order; it's static.
As long as you're looking at some static description of matches, and can statically reason about partitioning based on static ordering specifications.
But what we want are dynamics; because we're in a dynamic language (in particular a LISP) and because we want extensibility as a modular system API, this won't cut it for us.

So how can we get partitionability, reasonability, predictability and modularity?
Perhaps via some layering of hierarchical structure which takes care of a top level partitioning?
How do you maintain flexilibity here?
Can we extend the notion of the protocol to itself be more dynamic and flexible in a way which ensures semantic clarity?
I don't know; right now it's just an idea worth exploring.


### A practical and motivating example

Right now I'm working on _datview_, a pattern for describing UI as Datomic data.

The idea behind datview is that we should be able to add metadata to our Datomic database schema which instructs the semi-automated construction of UI from this data.
By describing things like which entities should relate to which entities via what relationships, we can dynamically generate (e.g.) forms based on this data, together with the raw shape of the data as it exists.

The problem and blessing is that Datomic data is extremely extensible, flexible and open.
There _are no_ entity types.
And entities can have _whatever attributes_ we give them.
While this enables a great deal of flexibility, it also provides us with a challenge matching the problem statement above.

How can datview describe mappings from Datomic data to UI DOM (hiccup data, whatevs) flexibly, so that these tools aren't just disposable scaffolding, but a truly flexible, modular and extensible rendering framework that can span the life of an application?

This is the problem I'm trying to solve with Dynamatch.

<br/>
