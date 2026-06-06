# Real-Time Big Data Analytics on Amazon Product Reviews

> End-to-end big data pipeline processing 34.6 million Amazon reviews using Hadoop, Hive, Kafka, Spark and MongoDB.

## Project Overview

This project implements a complete big data pipeline that:
- Stores **24.3 GB** of clean data in **Hadoop HDFS**
- Queries data using **Apache Hive** SQL
- Streams **10,000 live reviews** using **Apache Kafka**
- Processes **29.9 million records** with **Apache Spark**
- Applies **K-Means clustering** to segment 18.5M customers
- Stores all results in **MongoDB**

##  Dataset

| Property | Value |

| Source | Amazon Product Reviews |
| Link | https://amazon-reviews-2023.github.io/ |
| Raw Reviews | 34,686,770 |
| Clean Records | 29,927,471 |
| Size in HDFS | 24.3 GB |

##  Tech Stack

![Hadoop](https://img.shields.io/badge/Hadoop-3.3.6-blue)
![Spark](https://img.shields.io/badge/Spark-3.5-orange)
![Kafka](https://img.shields.io/badge/Kafka-3.9-green)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-darkgreen)
![Python](https://img.shields.io/badge/Python-3.9-yellow)
