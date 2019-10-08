# Comparative Analysis of Phylogenetic Tree Construction Algorithms

**Team Members:**
1. Sharmilee Desai [05199796]
2. Lokesh Surya Paluri [19133444]

**Abstract:**

Most modern systems of classification are based on evolutionary relationships among organisms which is referred to as phylogeny. Classification systems based on phylogeny organize species in ways that reflect how they evolved from their common ancestors. A phylogenetic tree is a diagram that represents evolutionary relationships among organisms. Phylogenetic trees are hypotheses, not definitive facts. The availability of various tree construction algorithms calls for a need to analyze them on the basis of various parameters like run-time, memory consumption. The project intends to investigate algorithms based on Distance-Matrix, Maximum Parsimony, and Maximum likelihood. This comparative analysis would help determine the relative effectiveness of these techniques for various datasets.  

**Plan of Action:**
1. Literature survey of existing work in the following algorithms: 
   * Distance-Matrix (Neighbour joining, UPGMA)
   * Maximum Parsimony
   * Maximum likelihood
2. Formulating the pain points of the project, identify performance measures that need to be compared.
3. Identify datasets required as input for the algorithms, from PDB - Protein Data Bank and GeneBank.
4. Data Cleaning, formatting and pre-processing.
5. Explore packages available online [PHYLIP, PHYML] to check for desired algorithmic implementations.
6. Comparative Analysis of time and space complexities, and accuracy of the algorithms, based on the results obtained by running them on identified datasets.

**Work Distribution:**

Literature Survey, identifying performance measures will be done by both the members. Different Datasets will be identified and preprocessing will be done by one member, while the other will explore the packages to find the implementations of algorithms. The algorithms will be divided equally between the two members to carry out experiments using the cleaned data and come up with the analysis. 

**References:**
1. Fitch, W.M. and Margoliash, E., 1967. Construction of phylogenetic trees. Science, 155(3760), pp.279-284.
2. Saitou, N. and Imanishi, T., 1989. Relative efficiencies of the Fitch-Margoliash, maximum-parsimony, maximum-likelihood, minimum-evolution, and neighbor-joining methods of phylogenetic tree construction in obtaining the correct tree. Mol. Biol. Evol, 6(5), pp.514-525.
3. Naruya Saitou, Masatoshi Nei, The Neighbor-joining Method: A New Method for Reconstructing Phylogenetic Trees 
4. Chaung Peng, Distance Based Methods in Phylogenetic Tree Construction
5. Stephane Guindon, Olivier Gascuel, A Simple, Fast, and Accurate Method to Estimate Large Phylogenies by Maximum Likelihood
6. Dnaml -- DNA Maximum Likelihood program - http://evolution.genetics.washington.edu/phylip/doc/dnaml.html
7. Dnapars -- DNA Parsimony Program - http://evolution.genetics.washington.edu/phylip/doc/dnapars.html