# Kata
## Santa's Workshop Needs Your Help!

Santa gets millions of letters asking for presents each year. He needs help sorting through it all to make sure he fulfils each child’s wishes!

Many children have terrible handwriting, so the solution will need to be able to decipher the mail, as well as process emails, and voice phone calls, to generate toy orders for his elves to produce. These toy orders need to be consolidated into reports, as the elves need to know how many of each kind of toy needs to be produced.

The toy orders then have to be put together and stocked into Santa’s magic storeroom sack, with its specific location recorded along with child’s details.

While riding his sleigh, Santa needs locations of each home, what presents to deliver to which child, where in his sack he can find the presents, and any hazards he needs to be aware of when delivering these presents. Santa’s sleigh is as fast as lightning. He values speed and accuracy because the smallest mistakes can bring a child disappointment.


# Functional Requirements

## (As-Is) Existing Features

- (New Development)

## (To-Be) Incoming Features

- Santa reads Letters (millions)
- Child writes Letters 
- Processor decipher Mail, and then saves Mail
- Processor saves Email
- Processor saves PhoneCall
- Mail, Email, PhoneCall converts to (Incoming)Order
- Report consolidates (Incoming)Order
- Elf reads Report
- Elf produces Toy
- (Completed)Order stores into Sack
- (Completed)Order sends to Child

# Non-Functional Requirements

## Core 6

### Scalability
> Handle the expected number of users.
- Millions (more likely spike in 3 months before Christmas)

### Availability
> Stay up by avoiding downtime (e.g., replication).
- 99% Uptime to handle Orders

### Latency
> Meet acceptable response times for the use case.
- 5-10s Response Time (Since the system is internal, don't need to be as fast in term of response time)

### Reliability
> Always return correct results.
- 99.9% Reliable: Data needs to be as accurate as possible (Santa needs to deliver presents close to 100%)

### Consistency
> Keep data consistent across services and sources.
- 100% Consistent across systems


# Resource Estimation (Optional)
For clarifying ambiguous requirement such as "a lot of users" or "a lot of data"

## Number to Clarify
- Daily Users, Daily Active Users
    - Assuming 100 Millions Users (Child or its Parent) sending mail, email, and voice phone call each year
    
- Data Retention Time
    - at least 1 year
    - maybe more than 3 years for backup and error analysis

## Number to Estimate
- QPS (Queries Per Seconds): Read and write request rates.
    - 100 Millions Users per year
        - Assume 50% via mail/letters = 50 Millions/year = ~140K/day = 100 Write QPS
        - Assume 40% via emails = 40 Millions/year = ~110K/day = 75 Write QPS
        - Assume 10% via voice phone call = 10 Millions/year = ~28K/day = 20 Write QPS
    
- Throughput: Data transfer rate (GB/s) for media.
    - 1 Typical Letters = 
    - 1 Typical Email
    - 1 Typical Voice Call File
- Storage: Data size based on retention and object size.
- Bottlenecks: Likely limits (e.g., DB or QPS).

# Core Entities & API Design
> Design the Nouns and the Verbs of the System
## Core Entities
> The Nouns in the Functional Requirements
- General User (Children, Parents)
- Admin User (Santa, Elf)
- Letter
- Email
- VoiceCall
- Processor (AI)
- Order
- Report
- Toy
- Sack

## API Design
> The Verbs in the Functional Requirements
- ✅User writes Letter, via Processor
- ✅User sends Email, via Processor
- ✅User sends VoiceCall, via Processor
- ✅Processor creates Order
- ✅Report aggregates Order
- ✅User reads Report
- ✅User creates Toy

- ✅Sack contains Toy


# High-Level Design
Draw a high-level diagram showing:
- Components + interactions
- Data flow
- Traffic patterns (if relevant, e.g., push vs pull)
- DB schema + indexes (if needed)

## ContactDB
- ContactID
- ContactName
- Address
- ContentType (Letter, Mail, VoiceCall)
- ContentUrl

## OrderDB
- OrderID
- ContactName
- Address
- OrderStatus -> ["Not Started", "In-Progress", "Done"]
- ToyList <Toy[]>
    - Toy <Object>
        - ToyID
        - ToyName
        - Quantity
- CreatedAt

## ReportDB
- ReportID
- OrderList <OrderID[]>

## ToyDB
- ToyID
- ToyName
- RemainingQuantity


## SackDB
- SackID
- OrderList <Order[]>

# Detailed Design
Identify Detailed Problem, Possible Solutions and Trade-Offs