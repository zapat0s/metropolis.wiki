Metropolis works by creating an immutable world state and passing it around to the tasks processing the updates of each Entity. As such we need to concise data model that still contains the data needed for each task to make reasonably accurate decisions efficiently

# Goals
The data model must provide a way to do the following efficiently:
* Find location of any Entity on the map for rendering and navigation purposes.
* Find location of a lot so that buildings can be rendered in place.
* Find a path from any location on the map to any other location on the map following paths / roads.
* Find the services available near an area following paths / roads.

# Proposal
The simplest approach would be a map holding all entities that can be queried by Id. The road / path network would be a tree where nodes will refer to attached entities by id to be gotten from the aforementioned map.