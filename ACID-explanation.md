ACID is a set of four core properties that guarantee database transactions are processed reliably. In computer science, a transaction is a sequence of database operations treated as a single unit of work.
The acronym stands for Atomicity, Consistency, Isolation, and Durability.
## The 4 Pillars of ACID

* Atomicity (All or Nothing): Every single statement in a transaction (like updating a balance and creating a log) must succeed, or the entire transaction is rolled back. If a crash happens halfway through, the database reverts to its original state so no partial data is saved.
* Consistency (Valid Data Only): A transaction can only transition the database from one valid state to another, maintaining all predefined rules, constraints, and cascades. It prevents data corruption.
* Isolation (Independent Transactions): Multiple transactions happening at the same time must not interfere with each other. The database ensures that concurrent transactions execute as if they were running sequentially, preventing one transaction from reading uncommitted data from another.
* Durability (Permanence): Once a transaction is committed, its changes are permanently recorded in non-volatile memory (like a hard drive). Even if the power fails or the system crashes immediately after committing, the data remains safe.

## A Classic Example: Bank Transfer
Imagine you transfer $100 from Account A to Account B. This requires two steps: subtract $100 from A, and add $100 to B.

* Without Atomicity: The system could subtract $100 from A, crash, and the $100 vanishes into thin air because it was never added to B.
* Without Consistency: The system could allow Account A's balance to drop below zero, even if you have a database rule stating balances cannot be negative.
* Without Isolation: Another transaction might check Account A's balance mid-transfer and see an incorrect amount before the full transfer finishes.
* Without Durability: The system says "Transfer Successful," but a sudden power outage a second later wipes out the log, forgetting the money was ever moved.

Would you like to know how modern NoSQL databases handle ACID transactions differently compared to traditional SQL databases, or discuss database isolation levels?

