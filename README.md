# Smart Streaming Sim

I wanted to see where a player spends its data when a connection slows down.
The replay uses four-second segments of news, football and animation.

Run with Python 3.10 or newer:

```sh
python sim.py
```

Try `python sim.py --clip all --trace data/traces/home.csv` or point
`--trace` at another CSV. Each row sets the available kbps from its
timestamp onward. The last rate carries through the end of playback.
Use `--steps replay.csv` to see individual download times and buffer levels.

This is a simulation. The quality figures come from a precomputed proxy table,
with no real video or VMAF measurements. Quality per MB means average proxy
quality divided by total decimal MB. Rebuffer ratio means stall seconds
divided by clip seconds plus stall seconds. The playback target is eight
buffered seconds, or the whole clip if shorter.

The comparison calls `choose_level(state)` in `policy.py`. At the moment
it uses the same throughput rule as the baseline. See [DEVLOG.md](DEVLOG.md).
