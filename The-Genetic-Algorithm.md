### Individuals and Population
Each individual in this project has three genes, each representing the database ID of a post.  In an optimal solution the three genes would be the IDs of the three most related posts.  Initially the genes are randomly selected from a list of post IDs.  This project uses arbitrary IDs ranging from 1 to 1000 to represent a large number of posts. 

Several different population sizes of 10, 50 and 100 individuals are tested .  Smaller populations tend to quickly converge to a less optimal solution because the smaller populations contain fewer genes that are considered related in our model.  Test with real world traffic will need to find a population size that fits the volume of traffic and number of posts.  More posts means larger populations will be needed to evaluate a wider range of solutions but larger populations need more page visits because there are more individuals to evaluate.  If there is not enough traffic, it will take too long to create a new generation and posts that were related might not be related anymore.

### Crossover 
New parents are selected for each member of the next population.  The algorithm will try to select unique parents 10 times before using identical parents, and therefore passing on the parent without changing it.  Only 10 tries are made to select different parents because, as the number of generations increases, many genes disappear and the same genes could be selected frequently for new individuals, leaving several individuals with identical genes.  Parents are selected with a roulette wheel style function.  The best members of the population are assigned a larger section of the 'wheel' and a random point on the wheel is selected. With this method, the best members of the population are very likely to be selected but it is not impossible for less optimal solutions to be selected, preventing the algorithm from quickly getting stuck in a local minimum.

Once two parents have been selected, their genes are combined into a set (a single array without duplicates and no order).  A set is used because the order of the genes is not considered important for determining which posts are related.  From this set, three genes are chosen randomly to make up the new individual.  These genes are copied the the individual and the process is repeated for the next member of the population.

### Mutation
Mutation plays an important role in this algorithm; it allows new genes to be introduced into the population.  If a gene is not included in the initial random population, mutation is the only way for it to be introduced into a solution.  After a few generations, it is typical for many genes to disappear from the population because they are only part of poor solutions.  Mutation can re-introduce these genes later and check that they are still unrelated.

The mutation rate used in each of the tests was 10%, meaning each generation has a 1 in 10 chance that one gene of one individual would be changed to a random gene from the list of post IDs.  The test performed indicated that more random change might be necessary as genes not included in the original population are very unlikely to be introduced to the population, even with a 100% mutation rate.  The future work section describes alternative approaches to mutation for this algorithm.

### Elitism
The last step in the algorithm is to copy the best solution from the last population to the new population.  This ensures that the quality of the solution will never drop.  Copying the best member directly to the new population leaves the crossover free to take chances by selecting sub optimal solutions without the risk of moving further away from perfect solution.

## Web Traffic Model
Our model of web traffic