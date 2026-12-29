# Terraform Provider for Tado

Use the Tado provider to look up homes and zones, manage heating schedules,
and control geofencing.

## Look up your home

Save this example as `main.tf` in an empty directory. Replace `My Home` with
the name of your home in the Tado app.

```terraform
terraform {
  required_providers {
    tado = {
      source  = "gonzolino/tado"
      version = "~> 1.1"
    }
  }
}

provider "tado" {}

data "tado_home" "my_home" {
  name = "My Home"
}
```

Run `terraform init` to install the provider, then `terraform plan` to look up
the home. This example reads your home details without changing any settings.

If the provider cannot find a saved token, it opens a browser for you to
sign in to Tado. The default token path is `~/.tado_token.json`. To use
another location, set `TADO_TOKEN_PATH` or specify `token_path` in the
[provider configuration](docs/index.md). The provider setting takes
precedence over the environment variable. Keep the token file private.

## Data sources and resources

- [`tado_home`](docs/data-sources/home.md) looks up a home by name.
- [`tado_zone`](docs/data-sources/zone.md) looks up a zone within a home.
- [`tado_heating_schedule`](docs/resources/heating_schedule.md) manages a zone's heating timetable.
- [`tado_geofencing`](docs/resources/geofencing.md) sets a home's presence mode to `auto`, `home`, or `away`.

## Development

Use the Go version specified in [go.mod](go.mod). From the repository root,
run `go build .` to build the provider and `make test` to run the unit tests.

After changing the schema or [examples](examples/), run `make generate`
with Terraform installed to format the examples and regenerate the docs.

Run `make testacc` only against a Tado home you can use for testing.
Acceptance tests can change real settings.
