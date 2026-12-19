# Ukraine by Suburban Train

Ask your assistant how to cross Ukraine using only suburban (приміські) trains.
The plugin connects it to the public MCP server of
[rails.lad.lviv.ua](https://rails.lad.lviv.ua/), which is read-only and needs no
account or key.

![Plugin icon](plugin/.claude-plugin/icon.png)

## Install in Claude Code

```
/plugin install ua-suburban-rail --marketplace vbhjckfd/ua-suburban-rail-plugin
```

## What you can ask

- "How do I get from Kyiv to Lviv using only suburban trains?"
- "Show all suburban trains from Fastiv-1 tomorrow."
- "Where does suburban train 6001 stop, and when?"
- "Which suburban train stations are closest to the centre of Odesa?"

Station names work in Ukrainian and in Latin letters.

## Tools

- `plan_route`: the fastest route between two stations or cities, with transfers,
  running days and approximate fares
- `search_stations`: stations by name
- `nearest_stations`: stations closest to a point
- `station_timetable`: every train at a station on a date
- `train_timetable`: every stop of a train, by its number

## What it connects to

Only `https://rails.lad.lviv.ua/mcp`. It receives the tool inputs (station names,
dates, train numbers, coordinates) and does not store them. The plugin runs no
code on your computer.

This is an independent project, not an official railway service. It shows
scheduled times, not live delays, and sells no tickets.

[Privacy](https://rails.lad.lviv.ua/privacy/) ·
[Terms](https://rails.lad.lviv.ua/terms/) ·
[Support](https://github.com/vbhjckfd/ua-suburban-rail-plugin/issues)
