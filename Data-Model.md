Metropolis works by creating an immutable world state and passing it around to the tasks processing the updates of each Entity. As such we need to concise data model that still contains the data needed for each task to make reasonably accurate decisions efficiently

# Goals
The data model must provide a way to do the following efficiently:
* Find location of any Entity on the map for rendering and navigation purposes.
* Find location of a lot so that buildings can be rendered in place.
* Find a path from any location on the map to any other location on the map following paths / roads.
* Find the services available near an area following paths / roads.