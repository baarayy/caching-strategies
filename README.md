# Caching strategies lab

An interactive page that animates how reads and writes travel between an app, a cache and a database, with the matching line of Java highlighted at each step.

**Live:** https://baarayy.github.io/caching-strategies/

To run it locally, open `index.html` in a browser. There is no build step and nothing to install.

## What it covers

| Strategy | Side | In one line |
| --- | --- | --- |
| Cache-aside | Read | The app checks the cache, then the database, then stores a copy |
| Read-through | Read | A loader inside the cache fetches what is missing |
| Refresh-ahead | Read | Ageing entries reload in the background before they expire |
| Write-through | Write | The cache saves to the database before it answers |
| Write-behind | Write | The cache answers at once and saves later |
| Write-around | Write | Writes skip the cache and go straight to the database |

It also has a latency comparison, a cache stampede simulator and a step-by-step stale-write race.

## Things to try

1. **Write-behind:** write, then crash the cache before skipping time. The write is lost.
2. **Write-around:** read, write, then read again. The second read is stale until the entry expires.
3. **Refresh-ahead:** read, skip 4 s twice, then read. The app gets an instant answer while the entry reloads.

Latencies (1 ms cache, 40 ms database) and the 10 s time to live are sample values.

## How the code is laid out

Everything is in `index.html`. Each strategy is a set of generator functions that yield steps (`asideRead`, `throughWrite` and so on). The same functions drive the animation and the comparison figures. To add a strategy, add an entry to `LIST`.

The Java snippets are illustrative. `cache`, `store` and `db` stand for your own clients; the read-through and refresh-ahead examples use [Caffeine](https://github.com/ben-manes/caffeine).
