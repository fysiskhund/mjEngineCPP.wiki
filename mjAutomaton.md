mjAutomaton

One way to create autonomous entities is by creating a subclass that inherits from both mjObject and mjAutomaton, and specify the automaton states as an internal class to the autonomous entity.

This internal class should be a subclass of mjAutomatonState, and the specifics for each state can be specified in additional files.
To be able to use these new states, include them not in the autonomous class's *.h but rather in the autonomous class's *.cpp. This way the circular reference in definition is avoided.

Then, create and initialise the states in the autonomous class's constructor.