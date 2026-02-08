# simplebot
Simple cognitive prosthetic

* Telegram bot (Python)
* Built-in embedding model
* Built-in libql database (cloud-sync optional (Turso))
* Claude-SDK usage for tasks

## Interface

* Command line interface
* Scrolling queue of I/O and messages
* Onboarding
  * Ingest Telegram key
  * Ingest Turso keys
  * Setup and DB @ `~/simplebot.db`


## Schema

KV {id, key, value}

Node {id, slug, content}

Edge (node_from_id, node_to_id, note)

Vector (id, kind, thing_id, vector)


## Functionality

* When performing a task
  * Simplebot does a semantic search for a few related records
* After finishing a tash
  * Simplebot does a semantic search for related records and udpates them if appropriate: KV, Nodes and Edges
 
