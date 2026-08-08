# Pushing10

A free-time hobby "vibe coding" implementation of a mobile web version of the
mobile game *Pocket Planes*. Playable in the browser on your phone.

## Status

Early-stage and rough around the edges. A single-player-ish sandbox today, with
plans to become a multiplayer game running against a persistent world.

## Features (so far)

- Manage a fleet of planes across a map of airports
- Buy tickets, board and unboard passengers
- Fly routes — flights show live on the map
- Live state updates between screens
- Pixel-art plane favicon and retro icons

## Tech stack

- [Ruby on Rails 8](https://rubyonrails.org) (ESM import maps, no bundler)
- SQLite + the "solid" stack (solid_cache, solid_queue, solid_cable)
- Turbo + Stimulus (Hotwire) for a SPA-like experience
- Puma + Thruster, deployable as a Docker container via Kamal

## Getting started

```
bundle install
bin/rails db:prepare
bin/rails server
```

Open http://localhost:3000.

## Tests

```
bin/rails test
```

## Roadmap

- Multiplayer
- Persistent shared world
