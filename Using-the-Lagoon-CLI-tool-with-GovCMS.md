The [Lagoon CLI](https://amazeeio.github.io/lagoon-cli/commands/lagoon/) allows PaaS users to interacts with the GovCMS platform from the command line, and provides a method to control environment variables, deployments, and environments themselves.

## Link CLI with GovCMS
```
lagoon config add --lagoon govcms --graphql https://api-lagoon.govcms.amazee.io/graphql --hostname ssh-lagoon.govcms.amazee.io --port 30831 --ui http://dashboard.govcms.gov.au/
```

## Validate connectivity, show projects
```
lagoon list projects
```

[Read the docs](https://amazeeio.github.io/lagoon-cli/commands/lagoon/) for more information.