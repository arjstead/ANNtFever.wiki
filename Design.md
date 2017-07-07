# Chapter 2 - Design

There are some fundamental design decisions to make before development. 
1. How the genotype (genetic data) will encode the phenotype (neural network characteristics) and therefore how to design the genetics. 
2. How the neural network will operate and the characteristics of the neurons.
3. The fitness function to determine how to rate each phenotype.
4. The mechanics of mutations and breeding.

### 1. Genotype

I have decided on a direct encoding, meaning that the genotype will explicitly determine the phenotype as opposed to an indirect encoding which defines how to generate a network. This is because initially a relatively simple network will be used to control simple behaviour with few inputs and because evolution can handle all of the training and learning element. Once I have established the complexity of network required I will continue to add basic receptors and actuators to the most successful networks until I determine that the current approach is no longer feasible. 

Furthermore, because I want the network to be able to expand and evolve the required characteristics, the genotype needs to be able to expand and not be a fixed size.

### 2. Network

The network will be implemented as a connection weight table and excitement table. Each cycle a neuron will calculate its excitation by summing all of the excitement coming to it from all other neurons from the excitement table. It will calculate its output and update its connections on the excitement table as some function of its excitement and the weights on the connection weight table. 

Expansion of the network will simply require an additional row and column in the table.

The immediate issue that I see is that all spatial notion is lost, any neuron can connect to any other as opposed to connections existing between neighbouring neurons, which is what is predominantly seen in nature. The mutation mechanics may have to find some way of determining neighbours from the table and weighting mutations in favour of connecting neighbours.

