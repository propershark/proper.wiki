[excerpt from [6d3b2a](https://github.com/propershark/proper/pull/26/commits/6d3b2aef3fb16226bdb703ea1aea05c48b0574ac)]

For complex table views, I've found that code quality and separation of concerns is benefitted by
using view models, data sources, and view controllers as follows:

### 1. View models are static, stateless objects that transform data.

A view model's interface is a collection of static functions. These
functions are called by view controllers to transform values, such as
transforming a point to a list of nearby stations, or transforming a
time to its string representation. One view controller may have many
view models, as they exist simply to abstract logic away from the
controller. For view models which form a signal chain, I've introduced a
protocol `SignalChain` which provides a standard interface for chaining
view models together.

### 2. Data sources manage the table's state.

A view controller holds an instance of a data source, which it uses to
populate the table view. The view controller mutates data in the data
source via its interface, but the data source doesn't ever mutate itself, else
it would diverge from the UI without the view controller knowing about
it. In contrast with view models, which are largely functional and
immutable, data sources perform imperative operations on mutable state.

### 3. View controllers coordinate the UI by moving data through view models and into the data source.

"Hot" signals that are actively producing values are bound to a view
controller, where the are injected with side effects that update the
data source and the table's UI. The view controller sends its inputs
(e.g. parent data or sensory data) through view models. It represents
a sort of "declarative/imperative border" in the code where declarative
signal code becomes stateful operations influencing a view. View
controllers should avoid excessive business logic and focus on tying
together supporting objects in the application.