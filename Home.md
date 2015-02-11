Welcome to the gs-gama wiki!

`gs-gama` is a plug-in of the [agent-based simulation platform called GAMA](https://code.google.com/p/gama-platform/). It allows to connect a GAMA simulation with an external software supporting the NetStream protocol, such as GraphStream-based applications.

Gama agents can use its primitives to send graph events and to receive it. By receiving and processing these events, the external application can maintain and analyze a dynamic graph view.

A node or an edge is not necessarily a Gama agent since each GAMA agent can create a whole graph if needed. The agents can also receive graph events from external applications and use them to take their decisions.

## Documentation

* [[The GAMA to Graphstream API]] with complete specifications of all the primitives used by GAMA to send to or receive from a GraphStream-based application.
* [[The Graphstream to GAMA user guide]] explaining how to receive or send graph event from/to a GAMA simulation.

## Additional resources
 
* About [GraphStream](http://graphstream-project.org/doc/) events
* About [NetStream](https://github.com/graphstream/gs-netstream/wiki/NetStream-Manual) protocol
* About the [GAMA platform](https://code.google.com/p/gama-platform/)

## Feedback

You can send feedback through the [issue system](http://tracker.graphstream-project.org/) or contact me directly by [email](mailto:thibaut.demare@gmail.com).