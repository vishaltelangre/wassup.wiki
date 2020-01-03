## URL
https://demo.wassuphq.com

## Add-ons

- Heroku Postgres (Hobby Dev)
- Heroku Scheduler (Standard)

## Buildpacks

- https://buildpack-registry.s3.amazonaws.com/buildpacks/hashnuke/elixir.tgz
- https://github.com/gjaldon/heroku-buildpack-phoenix-static.git

## Environment variables

<img width="853" alt="Environment variables" src="https://user-images.githubusercontent.com/876195/71726274-9763f200-2e5c-11ea-8454-e2eee4d66990.png">

## Heroku Scheduler add-on commands

- `POOL_SIZE=2 mix run priv/repo/seeds.exs` (Every day at 8 AM UTC)