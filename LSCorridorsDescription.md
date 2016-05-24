# Brief description

LandScape Corridors (LSCorridors) is a free and open source package developed in Python that simulates multiple functional ecological corridors. 

The input to run LSCorridors is a resistance surface map and a raster map of possible source-target patches, a set of regions that will be connected by the simulated corridors. LSCorridors uses these maps and a least-cost path algorithm to generate multiple ecological corridors.

There are three main components that are gathered with the algorithm to generate ecological corridors:
- Biological species information: this information is included in simulations by (i) defining the resistance map, i.e., classifying the landscape in the species' view, and (ii) defining the scale at which the landscape elements affect the species (this works only for methods M2, M3, and M4, take a look here).
- Stochasticity: it is included in the model in two ways. First, there is variability in the initial (source) and final (target) positions of the corridors. The larger the size of sourge-target patches, the greater the variability in initial and final locations. Second, local resistance values are subject to random variation in each corridor simulation. Local variability in landscape resistance may be set by the user (parameter 'Variability').
- Influence of the landscape: there are three methods for including landscape influence on local resistance (M2, M3, and M4), so that landscape composition in the surroundings of a corridor matters for its outline.

For more information on the package details, look at the publication:

Ribeiro, J. W.; Santos, J. S.; Dodonov, P.; Martello, F.; Niebuhr, B. B. S.; Ribeiro, M. C. LandScape Corridors (LSCorridors): a new package for modeling ecological corridors based on landscape patterns and species requirements (under submission).