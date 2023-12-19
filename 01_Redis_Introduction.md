<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/en/thumb/6/6b/Redis_Logo.svg/1200px-Redis_Logo.svg.png" height="135" width="400">
</div>

# **Introduction**
In Redis, master-slave replication is a feature that allows you to create copies (slaves) of a Redis database from a primary instance (master). This replication mechanism is useful for various purposes, including data redundancy, load balancing, and high availability

## **Master Node**

* The master node is the primary Redis instance that holds the original dataset.
* It accepts write operations and serves as the source of truth for the data.

## **Slave Node**

* Slave nodes are copies of the master node. They replicate the data from the master.
* Slaves are read-only by default, meaning they can handle read operations but not write operations.


## **Problem Statement**

We need to setup Redis three master and three slave and ensure the seamless replication of data between them.