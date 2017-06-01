# Q&A

### Q: If my state model is isomorphic with my component tree, do I have to handle cleaning state model when elements unmount and I don't want to persist the data?

### Q: Say I have user data coming from API and I'm using the data in multiple places of my (large) application. How do I get the user data to my components? Do I store the user data in the global state object or in a separate model and then decompose it for the components to use? I want the shared user data to update if a component updates the data.

### Q: I have a component which owns some data and I want to share that data with another component, but want to make sure the other component cannot write to the data, only read it. What is the preferred way to handle this?

### Q: How do I share data between components which don't have any immediate common parent? I don't want to pass slices of state through unrelated components and end up with implicit intermediate components which need to pass state through them for my app to work.