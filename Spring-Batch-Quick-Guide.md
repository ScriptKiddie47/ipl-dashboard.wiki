### Thoughts

* A spring batch job , lets say user job.
* Each user job is made up of steps 
* Each Step is made up of 3 phases ( Reader [ Input ] , Processor , Writer  )

In our case , we only need 1 step. 
1. Reader -> Read Data from CSV
1. Processor -> Might change some Data
1. Writer -> Write to DB
