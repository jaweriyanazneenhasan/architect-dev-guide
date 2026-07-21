# architect-dev-guide
<p>Volume 1 – Core Concepts</p>
Term	One-Line Definition
<p>Latency	The time taken for data to travel from the source to the destination.</p>
<p>Throughput	The amount of data or number of requests a system can process per unit time.</p>
<p>Bandwidth	The maximum amount of data that can be transmitted over a network in a given time.</p>
<p>Scalability	The ability of a system to handle increasing workload by adding resources.</p>
<p>Vertical Scaling (Scale Up)	Increasing the capacity of a single server by adding more CPU, memory, or storage.</p>
<p>Horizontal Scaling (Scale Out)	Increasing system capacity by adding more servers to distribute the workload.</p>
<p>Availability	The percentage of time a system remains operational and accessible to users.</p>
<p>Reliability	The ability of a system to consistently perform its intended function without failures.</p>
<p>Fault Tolerance	The ability of a system to continue operating despite hardware or software failures.</p>
<p>Redundancy	Maintaining duplicate components or data to eliminate single points of failure.</p>
<p>Single Point of Failure (SPOF)	A component whose failure can cause the entire system to stop functioning.</p>
<p>High Availability (HA)	A system design that minimizes downtime through redundancy and failover mechanisms.</p>
<p>Failover	The automatic switching to a backup system when the primary system fails.</p>
<p>Disaster Recovery (DR)	The process of restoring systems and data after a major failure or disaster.</p>
<p>Performance	The overall efficiency and responsiveness of a system under workload.</p>
<p>Consistency	The guarantee that all users see the same data after an update.</p>
<p>Availability (CAP)	The guarantee that every request receives a response, even if the data is not the latest.</p>
<p>Partition Tolerance	The ability of a distributed system to continue operating despite network communication failures.</p>
<p>CAP Theorem	A distributed system can guarantee at most two of Consistency, Availability, and Partition Tolerance simultaneously.</p>
<p>ACID	A set of properties that ensure reliable and consistent database transactions.</p>
<p>Atomicity	Ensures that a transaction is completed entirely or not executed at all.</p>
<p>Consistency (ACID)	Ensures that every transaction moves the database from one valid state to another.</p>
<p>Isolation	Ensures that concurrent transactions do not interfere with one another.</p>
<p>Durability	Ensures that committed transaction data is permanently stored even after failures.</p>
<p>BASE	A consistency model prioritizing availability and eventual consistency in distributed systems.</p>
<p>Basically Available	Ensures the system remains operational even during failures.</p>
<p>Soft State	Allows the system state to change over time due to asynchronous updates.</p>
<p>Eventual Consistency	Guarantees that all replicas will converge to the same data if no new updates occur.</p>
<p>Strong Consistency	Guarantees that every read returns the most recent successful write.</p>
<p>Weak Consistency	Does not guarantee that a read immediately reflects the latest write.</p>
<p>Eventual Consistency Model	A distributed consistency model where data becomes consistent after propagation delays.</p>
<p>Synchronous Communication	A communication method where the sender waits for the receiver's response.</p>
<p>Asynchronous Communication	A communication method where the sender continues processing without waiting for a response.</p>
<p>Concurrency	The ability of a system to handle multiple tasks simultaneously.</p>
<p>Parallelism	The simultaneous execution of multiple tasks using multiple processors or cores.</p>
<p>Bottleneck	A resource or component that limits the overall performance of a system.</p>
<p>Load	The amount of work or number of requests being processed by a system.</p>
<p>Resource Utilization	The percentage of computing resources such as CPU, memory, or disk being used.</p>
<p>Response Time	The total time taken for a system to process a request and return a response.</p>
<p>Round Trip Time (RTT)	The time taken for a request to travel to a destination and for the response to return.</p>
<p>Network Partition	A failure where groups of nodes cannot communicate with each other due to network issues.</p>
<p>Distributed System	A collection of independent computers that work together as a single system.</p>

<p>Volume 2 – Networking</p>
<p>Term	One-Line Definition</p>
<p>DNS	Translates human-readable domain names into IP addresses.</p>
<p>CDN	A distributed network of edge servers that delivers content from locations closest to users.</p>
<p>Push CDN	A CDN where content is proactively uploaded from the origin server to edge servers.</p>
<p>Pull CDN	A CDN where edge servers automatically fetch content from the origin when requested.</p>
<p>Proxy	An intermediary server that forwards requests between a client and another server.</p>
<p>Reverse Proxy	A server that sits in front of backend servers and forwards client requests to them.</p>
<p>Forward Proxy	A proxy that represents clients and forwards their requests to external servers.</p>
<p>Load Balancer	Distributes incoming traffic across multiple servers to improve availability and performance.</p>
<p>Layer 4 Load Balancer	Routes traffic using transport-layer information like IP addresses and TCP/UDP ports.</p>
<p>Layer 7 Load Balancer	Routes requests based on application-layer data such as URLs, headers, or cookies.</p>
<p>Health Checks	Periodic tests to determine whether a server is healthy enough to receive traffic.</p>
<p>Sticky Sessions	A load-balancing technique that routes a user's requests to the same backend server.</p>
<p>SSL Termination	The process of decrypting HTTPS traffic at a load balancer or reverse proxy.</p>
<p>Anycast	A routing technique where multiple servers share the same IP address and the nearest one responds.</p>
<p>NAT	Maps private IP addresses to public IP addresses for Internet communication.</p>
<p>Firewall	A security system that filters network traffic based on predefined rules.</p>
<p>Volume 3 – Databases</p>
Term	One-Line Definition
<p>SQL	A relational database model that stores structured data in tables using SQL queries.</p>
<p>NoSQL	A class of databases designed for flexible schemas and horizontal scalability.</p>
<p>Relational Database	A database that organizes data into related tables with predefined schemas.</p>
<p>Key-Value Store	A NoSQL database that stores data as key-value pairs for fast lookups.</p>
<p>Document Store	A NoSQL database that stores semi-structured documents like JSON or BSON.</p>
<p>Wide Column Database	A NoSQL database that stores data in flexible column families for large-scale workloads.</p>
<p>Graph Database	A database optimized for storing and querying relationships between entities.</p>
<p>Replication	Creating copies of data across multiple database servers for availability and reliability.</p>
<p>Master–Replica	A replication model where one primary server handles writes and replicas handle reads.</p>
<p>Multi-Master	A replication model where multiple servers can accept write operations simultaneously.</p>
<p>Federation	Splitting databases by function or service to distribute workload.</p>
<p>Sharding	Horizontally partitioning data across multiple database servers.</p>
<p>Denormalization	Intentionally duplicating data to improve read performance.</p>
<p>Normalization	Organizing data to minimize redundancy and maintain consistency.</p>
<p>Index	A data structure that speeds up database searches.</p>
<p>Composite Index	An index built using multiple columns to optimize multi-column queries.</p>
<p>Query Optimization	Improving query execution to reduce response time and resource usage.</p>
<p>Transactions	A sequence of operations executed as a single atomic unit of work.</p>
<p>Volume 4 – Caching
Term	One-Line Definition
<p>Cache	A temporary storage layer that speeds up access to frequently used data.</p>
<p>Cache Hit	A request where the required data is successfully found in the cache.</p>
<p>Cache Miss	A request where the data is not found in the cache and must be fetched from the source.</p>
<p>Cache Eviction	The process of removing items from the cache to free space.</p>
<p>Cache Aside	An application-managed caching strategy where data is loaded into the cache on demand.</p>
<p>Read Through	A caching strategy where the cache automatically retrieves missing data from the database.</p>
<p>Write Through	A strategy where writes are simultaneously stored in both the cache and database.</p>
<p>Write Around	A strategy where writes bypass the cache and go directly to the database.</p>
<p>Write Behind	A strategy where writes are stored in the cache first and persisted to the database later.</p>
<p>Refresh Ahead	A strategy that refreshes cached data before it expires.</p>
<p>TTL	The duration after which cached data automatically expires.</p>
<p>LRU	A cache eviction policy that removes the least recently used item first.</p>
<p>LFU	A cache eviction policy that removes the least frequently used item first.</p>
<p>Distributed Cache	A cache shared across multiple servers to improve scalability and consistency.</p>
<p>Cache Invalidation	The process of removing or updating stale data from the cache.</p>
<p>Volume 5 – Distributed Systems</p>
Term	One-Line Definition
<p>Message Queue	A communication mechanism that stores messages until consumers process them.</p>
<p>Event Queue	A queue that stores events generated by producers for asynchronous processing.</p>
<p>Publish–Subscribe	A messaging pattern where publishers send messages without knowing the subscribers.</p>
<p>Event-Driven Architecture	A system design where components communicate through events.</p>
Kafka	A distributed event-streaming platform for high-throughput messaging.</p>
RabbitMQ	A message broker that reliably routes and delivers messages between applications.</p>
Idempotency	The property of producing the same result regardless of how many times an operation is repeated.</p>
Retry	The practice of attempting a failed operation again after an error.</p>
Dead Letter Queue	A queue that stores messages that could not be processed successfully.</p>
Backpressure	A mechanism that prevents producers from overwhelming consumers with too much data.</p>
Rate Limiting	Restricting the number of requests a client can make within a given time period.</p>
Circuit Breaker	A resilience pattern that stops repeated calls to a failing service.</p>
Bulkhead	A fault-isolation pattern that prevents failures from spreading across services.</p>
Retry Policy	Rules that define when and how failed operations should be retried.</p>
Volume 6 – APIs & Communication
Term	One-Line Definition
REST	An architectural style for building stateless web APIs using HTTP.</p>
SOAP	An XML-based messaging protocol for structured web service communication.</p>
RPC	A communication model that invokes remote functions as if they were local.</p>
gRPC	A high-performance RPC framework using Protocol Buffers over HTTP/2.</p>
HTTP	An application-layer protocol used for web communication.</p>
HTTPS	The encrypted and secure version of HTTP using TLS.</p>
TCP	A reliable, connection-oriented transport protocol.</p>
UDP	A fast, connectionless transport protocol without delivery guarantees.</p>
WebSocket	A protocol providing persistent bidirectional communication between client and server.</p>
Long Polling	A technique where clients keep HTTP requests open until new data becomes available.</p>
Server-Sent Events	A protocol that enables servers to push real-time updates to clients over HTTP.</p>
Serialization	The process of converting objects into a format suitable for storage or transmission.</p>
Protocol Buffers	A compact binary serialization format developed by Google.</p>
Volume 7 – Architecture</p>
Term	One-Line Definition
Monolith	An application where all functionality is built and deployed as a single unit.</p>
Microservices	An architecture that divides an application into small independent services.</p>
Service Discovery	A mechanism that enables services to dynamically locate each other.</p>
API Gateway	A single entry point that routes, secures, and manages API requests.</p>
Sidecar	A helper service deployed alongside an application to provide shared functionality.</p>
Service Mesh	An infrastructure layer that manages communication between microservices.</p>
Stateless Services	Services that do not retain client state between requests.</p>
Stateful Services	Services that maintain client or application state across requests.</p>
Event Sourcing	A pattern that stores every state change as a sequence of events.</p>
CQRS	A pattern that separates read operations from write operations.</p>
Volume 8 – Security
Term	One-Line Definition
Authentication	The process of verifying a user's identity.</p>
Authorization	The process of determining what an authenticated user is allowed to access.</p>
OAuth	An authorization framework that allows third-party applications to access resources securely.</p>
JWT	A compact token format used to securely transmit user identity and claims.</p>
TLS	A cryptographic protocol that secures network communication through encryption.</p>
Encryption	The process of converting readable data into ciphertext to prevent unauthorized access.</p>
Hashing	A one-way transformation that converts data into a fixed-length hash value.</p>
Salting	Adding random data before hashing to protect against precomputed attacks.</p>
Rate Limiting	Restricting request frequency to prevent abuse and resource exhaustion.</p>
WAF	A Web Application Firewall that protects web applications from HTTP-based attacks.</p>
CSRF	An attack that tricks authenticated users into performing unintended actions.</p>
XSS	An attack where malicious scripts are injected into trusted web pages.</p>
Volume 9 – Capacity Estimation</p>
Term	One-Line Definition
QPS	The number of queries or requests a system processes per second.</p>
DAU	The number of unique users who use an application each day.</p>
MAU	The number of unique users who use an application each month.</p>
Peak Traffic	The highest level of user requests or network activity during a specific period.</p>
Bandwidth	The maximum amount of data that can be transmitted over a network per unit time.</p>
Storage Estimation	Calculating the amount of disk space required to store application data.</p>
Memory Estimation	Calculating the RAM required to efficiently run an application or service.</p>
Back-of-the-envelope Calculations	Quick approximate calculations used to estimate system capacity and resource requirements during system design.</p>
