This page is for discussing ideas for future evolution of Calmm.

Calmm and all the libraries was and were born and have largely been developed in
the context of actual client projects.  Given that Calmm has now been used in
several projects, it would make sense to try to develop Calmm further into a
polished framework on its own.

Feel free to add your own thoughts on what you'd like to see in Calmm or where
you'd like to see Calmm in the future!  Just start a section with your GitHub
id.

## By @polytypic

### FRP library for Calmm

I'd like to see a new small FRP library developed to support Calmm.

Both Bacon and Kefir are designed to support method chaining and have most of
their combinators in the prototype chains of observables.  This means that
neither library is amenable to dead-code elimination using current bundlers
(WebPack, Rollup).  It would be better to have only free functions, which can be
dead-code eliminated by current bundlers.

Both Bacon and Kefir are quite slow.  Bacon also tends to take a lot of memory.
Kefir is 5x-10x faster and leaner than Bacon, but it should not be difficult to
implement Kefir style semantics to run much faster and leaner.

Most.js is the performance leader, but its design does not seem optimal for Calmm.
Most.js is about streams of events rather than time-varying properties.  In
Calmm we mostly deal with time-varying properties where we can and want to
always have a current value, skip duplicates, and possibly share the properties
with multiple observers.  Calmm style is to use stateless and applicative
properties rather than monadic and stateful streams of events like in Most.js.

Ideally I'd like to have semantics similar to Bacon with glitch avoidance.  My
current thinking, however, is to start with something simpler, like basically
largely copying the semantics of Kefir and implementing those semantics from
scratch while paying attention to avoiding performance pitfalls in Kefir such as
the creation and copying of event objects and quadratic manipulation of
subscriber lists.  I would estimate that it would be possible to get something
useful from such a simple premise within a couple of weekends of work.

### Splitting Util

Karet Util should be split into a number of libraries.  In particular, it would
be better to have separate libraries for lifted Ramda and Math modules.  This
way the separate lifted Ramda (and possibly other lifted libs) would be easy to
maintain and there would be no name collisions.  Also, given a new FRP library,
there should be no need for a curried version of Kefir.

### Supporting multiple VDOMs

Karet should be parameterized to support different VDOM implementations such as
React, Preact, Inferno, and possibly others.  It is not clear to me what is the
best way to go about such parameterization.

### Additional libraries

The core of Calmm is quite powerful on its own, but it could be useful to
provide somewhat more functionality out of the box.

* Validation library
* Routing library
* Undo-Redo library &mdash; the current Undo atom is not as flexible as it could be.
* Development tools (visualization of dependency graphs, time travel debugging, ...)

### Homepage

It would be nice to have a polished homepage for Calmm.