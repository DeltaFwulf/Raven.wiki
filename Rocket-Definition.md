The rocket shall consist of stages and modules.

The overall structure is as follows:

A single rocket may be simulated. This rocket consists of multiple stages, which are composed of different modules or

Modules are used to represent subsystem level or lower parts of each stage, for example a module may represent the avionics bay or simply a bulkhead. Modules are also differentiated by whether or not they are 'inside' or 'outside' of the stage. This determines whether they are used in aerodynamics calculations. <- this is probably a bad way of doing this, and we should probably make a single module that is the 'body tube' of each stage (how to handle stringers etc? use some 'inert structure' module to place these.

Here is a preliminary list of the different modules that are required to simulate a rocket flight:

- External structure: the outer surface of the rocket that interacts aerodynamically.
- Internal structure: inert mass that does not interact aerodynamically (bulkheads, stringers, etc)
- Tank: these contain propellants or pressurants and interact with the propulsion simulation, allowing fluid to flow into or out of them (mass, temperature, and pressure to be states tracked here)
- Nosecone: an aerodynamic device with different shape options than other structure.
- Fins: does what it says on the tin, can be placed at different angles and locations, with or without symmetry
- Motor: this is used by the propulsion simulation to give the location and performance of thrust forces etc. as it will define geometry and combustion chamber information.
- Parachutes and Recovery: to be added later, in a different simulation environment.

To build modules, you use a number of flexible primitive shapes. These shapes are one of a few types: full conic forms, constant thickness annular conic forms, rectangular prisms, polygonal lamina (fins), or equation driven shells of revolution (nosecones).

Each primitive shape should be able to tell you its mass, centre of mass, and moments of inertia about a centre of rotation passed into the calculating function.

Each primitive may be made of a single material, defined elsewhere, giving it different mechanical and physical properties as required.

To build a rocket, you must first build all required modules and add them into stages at the desired locations in the stage. Each stage has a root location (by convention, the +x centre of the structure) from which all modules are placed. The stages are then added to the rocket relative to the rocket's root location (same convention as for stages), allowing the rocket's physical form to be defined. This model will be used by the physics engine and force solvers during the flight simulation to update the vehicle's flight state.