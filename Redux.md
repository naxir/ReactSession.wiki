Redux:
JS Library
A complementary library to react that provides a way to easily keep the data(state) and events(Actions) 

Redux Terms:
	Every components does two things
	1) Render DOM based on some data. This data is called a state
	2) Listen to the users and other events and send them to JS functions. These are called Actions 
	Actions(Events)
	Actions have type and payload
	Action Creators are simple functions who job is to receive data from DOM events format it as a formal JSON Action object and return the object
	Reducers are functions that take state from Redux and action JSON object and returns a new state to be stored back in Redux
	Reducers functions are called by the Container containers where there is a user action
	If the reducer changes the state, Redux passes the new state to each component and React re-renders each component 
	Presentational Components concerned how things looks
	Container Components concerned with how things works
	To change something in state you need to dispatch an action 
	An action is a plain JavaScript object 
	Reducer is just a function that takes state and action as arguments and returns next state to the app
	All components gets their state from the store
	Components should send state changes to the store
Flux:
	 Flux is an application architecture pattern from Facebook for building client side web applications using unidirectional data flow
	Data in flux application flows in single direction

Redux 3 Principles:
	 1)Single Source of truth 
I.	All states resides in one places
II.	Redux calls this single source of truth 
III.	Data Structure of store ultimately up to you but it’s typically a deeply nested object for a real application
IV.	Flux multiple store approach
	2)State is read only 
I.	Application cannot modify the state directly 
II.	Store object itself has a very small API with only four methods store.dsipatch(action) ,store.subcribe(listener),store.getstate(),replaceReducer(nextReducer)
III.	There is no method for setting state
	3)Changes are made with pure functions 
I.	No side effects into any other part of the system 
II.	Return a value based on their parameters
III.	It does not make outside network calls or DB calls 
IV.	It value depends on its parameters
V.	Its arguments are immutable means does not changed

