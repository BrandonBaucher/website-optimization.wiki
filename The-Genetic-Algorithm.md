### Genes



 
### Individuals and Population
Each individual in this project has three genes, each representing the database ID of a post.  In an optimal solution the three genes would be the IDs of the three most related posts.  Initially the genes are randomly selected from a list of post IDs.  This project uses arbitrary IDs ranging from 1 to 1000 to represent a large number of posts. 

Several different population sizes of 10, 50 and 100 individuals are tested .  Smaller populations tend to quickly converge to a less optimal solution because the smaller populations contain fewer genes that are considered related in our model.

### Crossover 
unique parents
New parents are selected for each member of the next population.  Parents are selected with a roulette wheel style function.  The best members of the population are assigned a larger section of the 'wheel' and a random point on the wheel is selected. With this method the best members of the population are very likely to be selected but it is not impossible for less optimal solutions to be selected, preventing the algorithm from quickly getting stuck in a local minimum.

Once two parents have been selected, their genes are combined into a set (a single array without duplicates).  A set is used because order is not considered important for determining which posts are related.  From this set, three genes are chosen randomly to make up the new individual.  These genes are copied the the individual and the process is repeated for the next member of the population.

### Mutation

### Elitism

how our GA works
		elitism
		mutation rate
 		population sizes
		Gene order doesn’t matter

## Web Traffic Model
Our model of web traffic