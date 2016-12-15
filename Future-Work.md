## Plugin Integration

## Cost Function

## Click Tracking

## Accounting for Changes in Web Traffic
Currently the algorithm assumes that traffic will not change enough to impact a solutions fitness over time.  As traffic changes, a solutions fitness could drop but the algorithm does not have a way to introduce fresh genes.  If the traffic were to change after the algorithm had eliminated all but a few genes, mutation would be the only way to introduce new ones.  To account for changes in traffic and fitness after the algorithm has converged, it may be useful to eliminate a percentage of the population and generate new random solutions to introduce a large number of fresh genes. 