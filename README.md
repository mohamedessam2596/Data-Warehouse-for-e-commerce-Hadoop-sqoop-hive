# 🏗️ End-to-End Big Data Pipeline — MySQL → HDFS → Hive → Presto → Power BI

A fully containerized data engineering pipeline deployed on **AWS EC2**, ingesting transactional sales data from MySQL, distributing it across HDFS, querying it through Hive and Presto, and visualizing insights in Power BI.

---

## 📐 Architecture

![Pipeline Architecture](media/architecture.png)

| Layer | Technology | Role |
|---|---|---|
| Source | MySQL 5.7 | Transactional OLTP database |
| Ingestion | Apache Sqoop | Bulk data transfer to HDFS |
| Storage | HDFS (Hadoop 3.2.1) | Distributed file system |
| Warehouse | Apache Hive 2.3.2 | SQL-based data warehouse on HDFS |
| Query Engine | Presto 0.181 | High-performance distributed SQL |
| Visualization | Power BI | Business intelligence dashboards |
| Orchestration | Docker Compose | Multi-container service management |
| Infrastructure | AWS EC2 (t2.2xlarge) | Cloud compute host |

---

## 📊 Dashboard Preview

<table>
  <tr>
    <td><img src="media/dashboard_1.png" alt="Sales Overview Dashboard" width="500"/></td>
    <td><img src="media/dashboard_2.png" alt="Geo & Product Sales Dashboard" width="500"/></td>
  </tr>
  <tr>
    <td align="center"><em>Sales KPIs — Total Sales 1.11M, 1076 Orders, 240 Customers</em></td>
    <td align="center"><em>Territory & Product breakdowns via Presto → Power BI</em></td>
  </tr>
</table>

---

## 🗂️ Repository Structure

```
hadoop-sales-pipeline/
│
├── docker/
│   ├── docker-compose.yml          # Full stack: Hadoop, Hive, Sqoop, Presto, MySQL
│   └── setup_commands.txt           # EC2 provisioning & Docker setup steps
│
├── sql/
│   ├── 01_dataset_creation.sql     # MySQL schema + seed data (AdventureWorks-based)
│   └── 02_views_creation.sql       # Business views for Sqoop export targets
│
├── sqoop/
│   └── 03_sqoop_import_commands.txt # Sqoop jobs: MySQL views → HDFS directories
│
├── hive/
│   └── 08_analytic_queries.hql     # Hive analytical queries (window functions, rollups)
│
├── docs/
│   └── ec2_container_commands.txt   # SSH tunneling, port forwarding, container access
│
└── media/
    ├── architecture.png
    ├── dashboard_1.png
    └── dashboard_2.png
```

---

## 🚀 Getting Started

### Prerequisites

- AWS account with EC2 access
- SSH key pair (`.pem` file)
- Docker & Docker Compose installed on EC2

### 1 — Provision EC2

Launch a **t2.2xlarge** instance with **Amazon Linux 2 AMI**, 96 GB storage, and open ports 0–10000.

```bash
ssh -i "your-key.pem" ec2-user@<your-ec2-ip>
```

Then install Docker and Docker Compose — full commands in [`docker/setup_commands.txt`](docker/setup_commands.txt).

### 2 — Start the Stack

Follow instruction in in docker folder 

### 4 — Load MySQL Data

```bash
docker exec -it ra_mysql bash
mysql -u root -p   # password: example
```

Run the schema and seed script:

```sql
source /path/to/sql/01_dataset_creation.sql
source /path/to/sql/02_views_creation.sql
```

### 5 — Ingest Data into HDFS via Sqoop

```bash
docker exec -it ra_sqoop bash
```

Run the import jobs from [`sqoop/03_sqoop_import_commands.txt`](sqoop/03_sqoop_import_commands.txt). Each job exports a MySQL view into an HDFS directory:



### 6 — Query with Hive

```bash
docker exec -it ra_hive-server bash
hive
```

Sample analytical queries are in [`hive/08_analytic_queries.hql`](hive/08_analytic_queries.hql), including:

- Sales contribution by customer with discount analysis
- Window functions for territory-level quota attainment
- Customer purchasing patterns by income, education, gender (`GROUPING SETS`, `ROLLUP`)
- Year-to-date percentage contribution per customer

### 7 — Connect Power BI via Presto

Use the **Presto ODBC/JDBC connector** in Power BI Desktop, pointing to `localhost:8089`. The Hive-managed tables are accessible through Presto's Hive connector, enabling direct dashboard authoring without exporting data.

## 🐳 Services & Ports

| Service | Port | UI |
|---|---|---|
| HDFS NameNode | 9870 | http://localhost:9870 |
| HDFS DataNode | 9864 | http://localhost:9864 |
| YARN ResourceManager | 8088 | http://localhost:8088 |
| HiveServer2 | 10000 | JDBC/Beeline |
| Hive Metastore | 9083 | Internal |
| Presto | 8089 | http://localhost:8089 |
| JupyterLab | 4888 | http://localhost:4888 |
| HUE (HDFS Browser) | 1088 | http://localhost:1088 |
| MySQL | 3306 | mysql client |

---

## 🛑 Teardown

```bash
# Stop containers (preserves volumes)
docker-compose stop

# Remove containers and networks (preserves named volumes)
docker-compose down

# Stop Docker service on EC2
sudo systemctl stop docker
```

> ⚠️ Remember to **stop your EC2 instance** after use to avoid unnecessary charges.

---

## 🧰 Tech Stack

![Hadoop](https://img.shields.io/badge/Hadoop-3.2.1-yellow?logo=apache)
![Hive](https://img.shields.io/badge/Hive-2.3.2-yellow?logo=apache-hive)
![MySQL](https://img.shields.io/badge/MySQL-5.7-blue?logo=mysql)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?logo=docker)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws)
![PowerBI](https://img.shields.io/badge/Power_BI-Dashboard-yellow?logo=power-bi)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
