## URL
https://demo.wassuphq.com

## Add-ons

- Heroku Postgres (Hobby Dev)
- Heroku Scheduler (Standard)

## Buildpacks

- https://buildpack-registry.s3.amazonaws.com/buildpacks/hashnuke/elixir.tgz
- https://github.com/gjaldon/heroku-buildpack-phoenix-static.git

## Environment variables

<img width="868" alt="Environment variables" src="https://user-images.githubusercontent.com/876195/73140634-1b4a7c00-40a1-11ea-8e39-c0f24c4eb541.png">

## Heroku Scheduler add-on commands

- `POOL_SIZE=2 mix run priv/repo/seeds.exs` (Every day at 8 AM UTC)