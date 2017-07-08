# Chapter 2 - Design

There are some fundamental design decisions to make before development. 
1. How the genotype (genetic data) will encode the phenotype (neural network characteristics) and therefore how to design the genetics. 
2. How the neural network will operate and the characteristics of the neurons.
3. The fitness function to determine how to rate each phenotype.
4. The mechanics of mutations and breeding.

### 1. Genotype

The genotype directly encodes the network in a similar manner to the NEAT methodology [3]. A genome is a variable number of node alleles and connection alleles which define the nodes and connections in the network. The data in each allele encodes one item on the graph and its parametres such as weight, bias, threshold and activation function. Due to the lack of a fixed structure, genetic history is encoded to be able to match genes that encode the same feature in different genomes. 

### 2. Network



