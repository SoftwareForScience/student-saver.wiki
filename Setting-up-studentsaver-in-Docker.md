## Table of Contents
1. [Prerequisite](#prerequisite)
2. [Installation](#search-for-discount)
3. [Create discount entry](#create-discount-entry)
4. [Upvote/downvote coupon](#upvotedownvote-discount)
5. [Revert upvote/downvote coupon](#revert-upvotedownvote-discount)

### Prerequisite

* Docker environment (https://docs.docker.com/install/)
* Mysql database that runs in a container (https://hub.docker.com/_/mysql)
* Network connection between the two containers (the API needs a connection to a database for it to work)

### Installation

studentsaver is made out of three components: The backend, The front-end and The database. We recommend to containerize everything so you will need to run three containers in total, one container for each component. 

