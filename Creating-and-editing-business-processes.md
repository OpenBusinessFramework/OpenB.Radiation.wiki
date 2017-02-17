# What are business processes

Business processes consist of _states_, _transitions_, _events_ and _business rules_.

## What is a state
A state can have a number of events which will be triggered when the transition to that state was successful. Events can be ordered for processing. A state has a key for reference, a simple name and a description of what the state is all about. 

For example:
When a new person is being added to a repository a trigger will start an new process which will check the place of residence the person through a business rule and according to the result an event will be triggered which sends some regional information to the new person added and also events which send the information to connected systems will be triggered.