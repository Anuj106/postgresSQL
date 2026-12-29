# postgresSQL
A simple postgres image.

Our goal is to understand how a PostgreSQL image is built, how a container runs, how Docker networking works, and how Airflow communicates with PostgreSQL.

I'll explain each component, including what happens internally.
1. First, understand what we're building
You want independent software components running in independent containers.

For now, let's build only PostgreSQL. Later, we'll add Airflow.
Target architecture
Airflow container

DAG + SQL operator + PostgreSQL client

TCP connection — port 5432

PostgreSQL container

PostgreSQL database server
Running independently

Docker named volume

Persistent database files


The important distinction:

Airflow will not launch PostgreSQL every time it executes SQL.

Instead:
1. PostgreSQL starts and keeps running.
2. Airflow establishes a connection to PostgreSQL.
3. Airflow sends SQL.
4. PostgreSQL executes it.
5. PostgreSQL returns the result.
This is how real data pipelines commonly work.
2. Understand the four fundamental Docker concepts
Before writing code, understand these.
Concept	Meaning	Our example
Image	Blueprint/package	PostgreSQL image
Container	Running instance of an image	PostgreSQL server
Volume	Persistent storage	Database files
Network	Communication between containers	Airflow ↔ PostgreSQL
Think of it this way:
- Image = recipe.
- Container = running application created from the recipe.
- Volume = hard drive.
- Network = communication channel.
One image can create multiple containers.

For example, you could create three PostgreSQL containers from the same image, each with a different database and volume.
3. Create your Git project structure
Inside your existing lead-data-engineer-prep repository, create:
lead-data-engineer-prep/
│
└── docker-learning/
    │
    ├── docker-compose.yaml
    ├── .env
    ├── .env.example
    ├── .gitignore
    │
    └── postgres/
        │
        ├── Dockerfile
        │
        └── init/
            └── 01-create-tables.sql


Why this structure?
- Dockerfile describes how to build the image.
- init/ contains database initialization scripts.
- docker-compose.yaml describes how to run the container.
- .env contains runtime configuration and credentials.
4. Build your first PostgreSQL image
First, understand something important.

We are not writing PostgreSQL ourselves.

We are taking an existing PostgreSQL image and customizing it.

This is called building a custom image using a base image.
Step 1: Create Dockerfile
File: postgres/Dockerfile
FROM postgres:17-alpine

COPY init/ /docker-entrypoint-initdb.d/

EXPOSE 5432


Let's understand every instruction.
A. FROM
FROM postgres:17-alpine


This tells Docker:

"Use the official PostgreSQL 17 Alpine image as my starting point."

What happens internally?
1. Docker checks whether this image exists locally.
2. If it doesn't, Docker downloads it from the image registry.
3. Docker uses it as the base filesystem for your image.
Why Alpine?

Alpine Linux is a lightweight Linux distribution.

It generally results in a smaller image than a full Debian-based image.
B. COPY
COPY init/ /docker-entrypoint-initdb.d/


This is particularly important.

It copies your local SQL initialization files into the image.

For example:
Your computer:

postgres/
    Dockerfile
    init/
        01-create-tables.sql


Becomes:
Inside image:

/docker-entrypoint-initdb.d/
    01-create-tables.sql


The official PostgreSQL image has an entrypoint script that recognizes this directory.

During the first initialization of an empty database directory, it executes supported SQL scripts found there.
C. EXPOSE
EXPOSE 5432


PostgreSQL listens on port 5432 by default.

This instruction documents that port.

Important: EXPOSE does not actually publish the port to your Mac. We will do that in Docker Compose.
5. Create the SQL initialization script
File: postgres/init/01-create-tables.sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    customer_name VARCHAR(100),
    city VARCHAR(100)
);

INSERT INTO customers VALUES
(1, 'Anuj', 'Bengaluru'),
(2, 'Rahul', 'Pune'),
(3, 'Amit', 'Delhi');


What happens when PostgreSQL starts for the first time?
1. The PostgreSQL entrypoint checks the database directory.
2. It finds that the directory is empty.
3. It initializes a new database cluster.
4. It creates the configured database and user.
5. It executes the SQL script in the initialization directory.
You now have a database with a customers table.

Important: These initialization scripts do not execute every time the container restarts. They execute when PostgreSQL initializes an empty data directory.
6. Understand Docker image building
Now we build the image.

Open the terminal in:
lead-data-engineer-prep/docker-learning/


Execute:
docker build -t my-postgres:1.0 ./postgres


Let's break this down.
Part	Meaning
docker build	Build an image
-t	Assign a name/tag
my-postgres	Image name
1.0	Image version
./postgres	Build context
What is build context?

The build context is the collection of files Docker can access when executing instructions such as COPY.

In our case:
./postgres
    Dockerfile
    init/


Docker sends this directory as the build context to the builder.

The Dockerfile's COPY init/ refers to the init directory inside that context.
What happens internally during the build?
1. Docker reads the Dockerfile.
2. Docker obtains the base PostgreSQL image.
3. Docker creates a new image layer containing the copied SQL files.
4. Docker records image configuration, including exposed port metadata.
5. Docker tags the resulting image as my-postgres:1.0.
Check your image:
docker images


Inspect its layers:
docker history my-postgres:1.0


This is how you begin understanding image layering.
7. Now create a container
Building an image does not start PostgreSQL.

It only creates the blueprint.

To start a container:
docker run -d \
  --name my-postgres-container \
  -e POSTGRES_USER=labuser \
  -e POSTGRES_PASSWORD=localpass123 \
  -e POSTGRES_DB=labdb \
  -p 5432:5432 \
  my-postgres:1.0


Let's understand every argument.
Argument	Meaning
docker run	Create and start a container
-d	Run in background
--name	Assign container name
-e	Pass environment variables
-p	Publish a port
my-postgres:1.0	Image to use
What happens internally?
1. Docker creates a writable container layer over the image's read-only layers.
2. Docker configures the container's environment variables.
3. Docker configures its network interface.
4. Docker starts the container's configured entrypoint.
5. The PostgreSQL entrypoint initializes the database.
6. PostgreSQL starts listening on port 5432.
Check whether it is running:
docker ps


View its logs:
docker logs -f my-postgres-container


8. Understand port mapping
This is one of the most important concepts.

We used:
-p 5432:5432


The syntax is:
-p HOST_PORT:CONTAINER_PORT


Your Mac
localhost:5432

Docker port forwarding

PostgreSQL container
container-port:5432


When you connect from your Mac to localhost:5432, Docker forwards that traffic to port 5432 inside the PostgreSQL container.

But when Airflow is running in another container, we will use a different connection method. More on that shortly.
9. Test PostgreSQL
Let's execute a query.
docker exec -it my-postgres-container \
  psql -U labuser -d labdb


You are now inside the PostgreSQL command-line client.

Run:
SELECT * FROM customers;


Expected result:
customer_id	customer_name	city
1	Anuj	Bengaluru
2	Rahul	Pune
3	Amit	Delhi
Exit:
\q


You have now built an image and run a database container.
10. Understand persistent storage
There is a problem with our current setup.

Imagine:
1. PostgreSQL contains 10 million records.
2. You remove the container.
3. You create a new container from the image.
What happens to your database?

Without persistent storage, database files in the container's writable layer are lost when the container is removed.

This is why we use Docker volumes.
PostgreSQL container
PostgreSQL server

Reads and writes database files

Docker named volume

PostgreSQL data directory


For PostgreSQL, the data directory is:
/var/lib/postgresql/data


Run a container with a named volume:
docker run -d \
  --name my-postgres-container \
  -e POSTGRES_USER=labuser \
  -e POSTGRES_PASSWORD=localpass123 \
  -e POSTGRES_DB=labdb \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  my-postgres:1.0


Now the data survives ordinary container removal and recreation, as long as the volume is retained.
11. Understand container-to-container networking
This is the most important part for your eventual Airflow architecture.

Imagine two containers:
- Airflow
- PostgreSQL
They need to communicate.

Docker provides virtual networks for this.

When two containers are attached to the same user-defined Docker network, they can communicate using their container/service names.

For example:
Airflow container
       |
       | TCP connection
       |
       | Hostname: postgres
       | Port: 5432
       |
       v
PostgreSQL container


Create a network:
docker network create data-pipeline-network


Attach PostgreSQL:
docker network connect data-pipeline-network my-postgres-container


Later, when we create Airflow, we will attach it to the same network.

Why use postgres rather than localhost?

Because inside Airflow:
- localhost means the Airflow container itself.
- postgres resolves to the PostgreSQL container's network address through Docker DNS.
This is a fundamental Docker networking concept.
12. Now understand how Airflow will execute SQL
This is where your architecture comes together.

Suppose your DAG contains:
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator

execute_query = SQLExecuteQueryOperator(
    task_id="execute_query",
    conn_id="postgres_connection",
    sql="SELECT * FROM customers;"
)


The Airflow connection contains:
Setting	Value
Connection ID	postgres_connection
Connection type	Postgres
Host	postgres
Port	5432
Database	labdb
Username	labuser
Password	localpass123
What happens internally?
1. Airflow scheduler
   
   Schedules the DAG task.
2. Airflow task execution
   
   The operator receives the SQL statement and connection ID.
3. PostgreSQL hook
   
   Airflow uses the PostgreSQL provider to establish a database connection.
4. Network communication
   
   The PostgreSQL client resolves postgres and opens a TCP connection on port 5432.
5. PostgreSQL server
   
   Authenticates the user, executes SQL and returns results.
6. Airflow
   
   Receives the result. Small results can be pushed to XCom.
The operator does not need Docker access to run the SQL.

It simply communicates with the database using the PostgreSQL protocol.

For new Airflow development, use SQLExecuteQueryOperator; PostgresOperator is an older operator approach.
13. Now let's put it together using Docker Compose
Rather than managing all the docker run arguments manually, Docker Compose lets us define the environment declaratively.

Create docker-compose.yaml:
services:

  postgres:
    build:
      context: ./postgres
      dockerfile: Dockerfile

    image: my-postgres:1.0

    container_name: my-postgres-container

    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  postgres_data:


Create .env:
POSTGRES_USER=labuser
POSTGRES_PASSWORD=localpass123
POSTGRES_DB=labdb


Create .env.example with placeholder credentials and add .env to .gitignore.

Start PostgreSQL:
docker compose up -d --build


Check:
docker compose ps


Stop and remove the container:
docker compose down


Your named volume remains.

To remove the volume and database data as well:
docker compose down -v


Be careful: this is destructive.
14. Image vs container lifecycle
Understand this sequence:
Dockerfile

Instructions

Docker build

Creates image

Docker image

Reusable template

Docker run / Compose up

Creates and starts container

Running PostgreSQL container

Database server accepting connections


Useful commands:
Command	Purpose
docker build	Build image
docker images	List images
docker run	Create and start container
docker ps	List running containers
docker stop	Stop container
docker start	Start existing container
docker rm	Remove container
docker rmi	Remove image
docker inspect	Inspect configuration
docker logs	View container logs
docker exec	Execute command inside container