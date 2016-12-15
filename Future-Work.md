## Plugin Integration

## Cost Function
The current implementation uses the average click rate of the current population to determine what makes a good click rate for a given individual.  A better solution could take an average click rate over several generations.  Alternatively an arbitrary click rate could be chosen based on a desired target for something like adds on a webpage.  The algorithm could be used to reach a 10% click rate on an add instead of a related post so that money can be made from adds without funneling traffic away from the website by sending people to adds instead.

## Click Tracking
The sample front end javascript used in the project relies on adding id tags to each html href on the page.  With more time and better wordpress integration, the front end could be modified to track click rates better.  Javascript could also be written to detect when people leave the page by closing their browser or hitting the back button.  Such actions will currently be ignored and will not factor into the click rate of the related posts. 

## Accounting for Changes in Web Traffic
Currently the algorithm assumes that traffic will not change enough to impact a solutions fitness over time.  As traffic changes, a solutions fitness could drop but the algorithm does not have a way to introduce fresh genes.  If the traffic were to change after the algorithm had eliminated all but a few genes, mutation would be the only way to introduce new ones.  To account for changes in traffic and fitness after the algorithm has converged, it may be useful to eliminate a percentage of the population and generate new random solutions to introduce a large number of fresh genes. 