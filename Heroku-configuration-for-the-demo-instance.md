## URL
https://demo.wassuphq.com

## Add-ons

- Heroku Postgres (Hobby Dev)
- Heroku Scheduler (Standard)

## Buildpacks

- https://buildpack-registry.s3.amazonaws.com/buildpacks/hashnuke/elixir.tgz
- https://github.com/gjaldon/heroku-buildpack-phoenix-static.git

## Environment variables

<img width="868" alt="Environment variables" src="https://user-images.githubusercontent.com/876195/71744325-e32e8f80-2e8c-11ea-90fd-a05def004b40.png">

## Heroku Scheduler add-on commands

- `POOL_SIZE=2 mix run priv/repo/seeds.exs` (Every day at 8 AM UTC)