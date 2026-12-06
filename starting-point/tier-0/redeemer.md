# Redeemer – Redis Enumeration

**A Cyber Spiral project**

## Lab overview

| Property | Details |
|---|---|
| Platform | Hack The Box |
| Category | Starting Point – Tier 0 |
| Lab | Redeemer |
| Status | Completed |
| Date | 2026-12-06 |
| Focus | Service enumeration and Redis fundamentals |

## Learning objectives

- Identify network services using Nmap.
- Understand Redis and its key-value data model.
- Connect to a Redis instance using its command-line client.
- Enumerate logical databases, keys and data types.
- Understand the security implications of unauthenticated database access.

## Tools used

- Kali Linux
- OpenVPN
- Nmap
- redis-cli

## Methodology

I started with network enumeration and identified a Redis service. I then used the Redis command-line client to explore server information, logical databases and stored data. I kept the enumeration read-only.

## Redis fundamentals

Redis is an in-memory data store that supports several data structures, including strings, hashes, lists, sets and sorted sets. Its default TCP port is 6379. Redis can also persist data to disk, depending on configuration.

### General command reference

These are generic Redis commands for use in an authorized test environment, not a lab walkthrough.

| Command | Purpose |
|---|---|
| `redis-cli -h HOST -p PORT` | Connect to a Redis server |
| `INFO` | Display server information and statistics |
| `INFO keyspace` | Display statistics about databases containing keys |
| `SELECT INDEX` | Select a logical database |
| `DBSIZE` | Count keys in the selected database |
| `SCAN 0` | Begin incremental key enumeration |
| `TYPE KEY` | Identify the data type of a key |
| `GET KEY` | Retrieve the value of a string key |

Continue `SCAN` with the returned cursor until it returns zero. Avoid using `KEYS *` on large production databases because it may block the server while processing the keyspace.

## Challenges and mistakes

During enumeration, I initially confused a key name with its data type. After identifying a key as a string, I attempted to retrieve the type name instead of the actual key.

This helped me understand the difference between a key, its data type and its value. Redis commands are data-type-specific: `TYPE` identifies the type, while `GET` retrieves a string value by its key name.

## Security observations

The lab demonstrated how a Redis instance accessible without authentication can expose stored information to an unauthorized client. Actual impact depends on network exposure, privileges, configuration and the sensitivity of the data.

Recommended controls include restricting network access, configuring authentication and least-privilege ACLs where supported, and using encrypted transport where appropriate.

## Lessons learned

- Default port scans do not cover every TCP port.
- A port number suggests a service but does not prove its identity.
- Selecting a database does not automatically display its contents.
- A key name is not the same as its data type or value.
- Understanding a protocol is more useful than memorizing isolated commands.

## References

- [Redis documentation](https://redis.io/docs/latest/)
- [Redis command reference](https://redis.io/docs/latest/commands/)
- [Nmap reference guide](https://nmap.org/book/man.html)

---

This note documents personal learning outcomes. Lab flags, task answers, target addresses and VPN configuration files are intentionally omitted.
