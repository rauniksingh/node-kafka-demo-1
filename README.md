# node-kafka-demo-1

KafkaJS demo with one producer and multiple independent consumers.

## Overview
`producer.js` generates ball-by-ball "match events" and publishes them to a Kafka topic named `match-events`.

The following consumers independently subscribe to the same topic (each uses its own consumer group by default):
1. `scoreboard.js` aggregates totals per match
2. `commentry.js` (typo in filename) prints commentary per event
3. `analytics.js` keeps per-match batsman run totals

`admin.js` ensures the topic exists (idempotent).

## Kafka topic
Topic: `match-events`

Admin-created settings (in `admin.js`):
- `numPartitions`: `2`
- `replicationFactor`: `1`

Partitioning detail:
- The producer sets `key: String(matchId)`, so events for a match should consistently land on the same partition.

## Message schema
Each Kafka message value is JSON with this shape:
```json
{
  "matchId": 1,
  "matchName": "MI vs CSK",
  "ball": 1,
  "batsman": "Rohit",
  "runs": 4,
  "isWicket": false,
  "at": "2026-03-20T12:34:56.789Z"
}
```

How fields are produced (in `producer.js`):
- `matchId`: `1` or `2`
- `matchName`: taken from a small demo map
- `ball`: `1..12` (two matches interleaved, so you'll see 24 events total)
- `isWicket`: `true` for a "W" outcome
- `runs`: `0` when `isWicket` is `true`, otherwise the random outcome number
- `at`: ISO timestamp

## How to run
### Prerequisites
- Node.js installed
- Kafka running and reachable at `localhost:9092` (PLAINTEXT)

This repo includes `server.properties` for a single-node KRaft-style broker configuration. The code does not start Kafka for you.

### 1. Install dependencies
```bash
npm install
```

### 2. Create the topic (once)
```bash
node admin.js
```

### 3. Start the consumers (in separate terminals)
```bash
node scoreboard.js
node commentry.js
node analytics.js
```

These consumers use `fromBeginning: true`, so on first startup for their consumer group they will read existing messages from the topic.

### 4. Start the producer
```bash
node producer.js
```

You should see logs printed by all consumers as events are processed.

## Environment variables
### `GROUP`
All consumers support overriding their consumer group:
- `scoreboard.js`: `process.env.GROUP || "scoreboard-group-1"`
- `commentry.js`: `process.env.GROUP || "commentary-group"`
- `analytics.js`: `process.env.GROUP || "analytics-group"`

Example:
```bash
GROUP=my-demo node scoreboard.js
```

## Notes
- If you re-run `producer.js`, consumers will continue from their last committed offsets for the given group IDs (so you may not see "from the beginning" again unless you use a new `GROUP` or reset offsets).
- `scoreboard.js` and `analytics.js` keep in-memory state only; restarting the scripts resets their computed aggregates.