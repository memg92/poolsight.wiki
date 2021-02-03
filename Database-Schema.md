Schema for PostgreSQL using SQLAlchemy ORM

![schema](https://github.com/memg92/poolsight/blob/main/assets/database_schema.png)

## `Users`

Table used to track users and associated credentials

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`username`|varchar(50)|not null, indexed, unique|
|`email`|varchar(255)|not null, indexed, unique|
|`hashedPassword`|binary|not null|
|`role`|varchar(40)|not null, indexed, unique|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* unique index on `username`
* unique index on `email`
* Relationship: User ***has many*** clients
* Relationship: User ***has many*** pools

## `Clients`

Table used for tracking user's clients and storing contact/billing information.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key|
|`firstname`|varchar(40)|not null|
|`lastname`|varchar(40)|not null|
|`street`|varchar(100)|not null|
|`city`|varchar(100)|not null|
|`state`|varchar(5)|not null|
|`email`|varchar(255)|not null|
|`phone`|varchar(40)|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Relationship: Client ***has one*** user
* Relationship: Client ***has many*** pools
  * Cascade delete orphan

## `Pools`

Table used for tracking client pools.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, foreign key|
|`client_id`|integer|not null, foreign key|
|`street`|varchar(100)|not null|
|`city`|varchar(100)|not null|
|`state`|varchar(5)|not null|
|`pool_size`|integer|not null|
|`property_type`|varchar(255)|not null, default: Residential|
|`monthly_rate`|integer|not null|
|`service_day`|varchar(1)|not null|
|`filter_cleaned`|date|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Relationship: Pool ***has one*** user
* Relationship: Pool ***has many*** repairs
  * Cascade delete orphan
* Relationship: Pool ***has many*** equipment
  * Cascade delete orphan

## `Repairs`

Table used to track pool repairs.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`pool_id`|integer|not null, foreign key|
|`title`|varchar(100)|not null|
|`description`|text||
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Relationship: Repair ***has one*** pool
* Relationship: Repair ***has many*** tasks
  * Cascade delete orphan

## `Tasks`

Table used to track pool repair tasks, allowing the user to mark as complete as the repair progresses.

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`repair_id`|integer|not null, foreign key|
|`title`|varchar(100)|not null|
|`description`|text||
|`rate`|integer|not null|
|`cost`|integer|not null|
|`complete`|boolean|not null, default: False|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Relationship: Task ***has one*** repair

---

Equipment schema to be finalized soon

---