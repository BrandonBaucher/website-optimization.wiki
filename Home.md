## Problem Description
This project attempts to create a Wordpress plugin that can automatically identify related posts so that they can be displayed on relevant web pages.  A genetic algorithm is used to optimize the groups of posts that are considered related.  The posts that are determined to be related can then be displayed on a side bar of the webpage with a separate Wordpress plugin.   
  
Wordpress posts are used in this project, but the algorithm could apply to any type of webpage, from blog posts or news articles to item pages in an online store.  

## Genetic Algorithms <!--- overview of GAs--->

In this project each post is considered to have 3 related posts.  A population of 10 to 100 different sets of 3 posts is generated randomly and evaluated by serving each member of the population to several visitors of the website.   The population members are evaluated based on how often a related post link is clicked and once every population member has been served several times and evaluated, a new population is generated.

## Potential Advantages
This method of choosing related posts requires no human intervention and is constantly refining the results.  This approach differs from other by trying to maximize how long a user stays on a website by showing links they are likely to click rather than grouping content by similarity as is often done on blogs, news sites or online stores.  The genetic algorithm starts with no preconception about what content is related and instead, uses measurements about a solution's quality to generate more solutions that are likely to keep the visitor on the webpage. 