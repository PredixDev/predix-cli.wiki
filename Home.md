# Introduction to the Predix CLI - Beta release
The Predix CLI is a wrapper over the CF CLI. It's intended to augment the CF CLI and simplify the common tasks a user performs on the Predix Cloud. We looked at the common pain points for the users and designed some commands to simplify those tasks. Let's just dive into the details of these commands.

## What does it do?

### Login without having to remember endpoints
When logging into the Predix Cloud you don't have to search/remember the different endpoint URLs. The `predix login` command prompts you the different PoPs and you just choose one of those
![](https://github.com/PredixDev/predix-cli/raw/gh-pages/predix_login.gif)
![](https://github.com/PredixDev/predix-cli/raw/gh-pages/px_login.gif)

### Context based autocomplete for CF commands and arguments
The Cloud Foundry CLI has a lot of functionality but most of the times users don't remember the order of the arguments or even what they named their apps or service instances.
The Predix CLI provides context sensitive autocomplete based on the command and arguments. It can look up orgs, spaces, apps, service instances, services, service plans, etc.
So if you were trying to create a new service instance you can lookup the different services and their plans while typing the command itself.
![](https://github.com/PredixDev/predix-cli/raw/gh-pages/predix_autocomplete.gif)

### Simplified create-service
A typical service on the catalog requires the issuer id (from the UAA) and you need to add the necessary scope on a client to be able to access it. So the typical steps to create a service and be able to use it are
1. Create service instance with a trusted issuer id
2. Lookup required oauth scopes from VCAP properties
3. Create/update client on the UAA instance with the required scopes

The `predix create-service` command encapsulates all these steps in a single command

```
NAME:
   predix create-service - Create a service instance
USAGE:
   predix create-service [command options] SERVICE PLAN SERVICE_INSTANCE <UAA_INSTANCE> <ASSET_INSTANCE> <TIMESERIES_INSTANCE> <ANALYTICS_CATALOG_INSTANCE>
OPTIONS:
   --admin-secret SECRET, -a SECRET                 The admin client SECRET
   --client-id CLIENT-ID, -c CLIENT-ID              The CLIENT-ID to set scopes on
   --client-secret CLIENT-SECRET, -s CLIENT-SECRET  The CLIENT-SECRET for the specified client-id
   --skip-ssl-validation                            Do not attempt to validate the target's SSL certificate
   --ca-cert file                                   Use the given CA certificate file to validate the target's SSL certificate
```

### Lookup service info
The `predix service-info` command looks up the VCAP services info for Predix service instances and presents it in a standardized format. Under the hood, it create an app, binds the service, looks up the info, then removes the binding and the app and presents the info in the standard format

```
NAME:
   px service-info - List info for a service instance
USAGE:
   px service-info SERVICE_INSTANCE

EXAMPLES:
Predix UAA:
{
  "http-header-name": ...,
  "http-header-value": ...,
  "issuerId": ...,
  "uri": ...
}

Predix Asset:
{
  "http-header-name": ...,
  "http-header-value": ...,
  "token-scopes": ...,
  "uri": ...
}
```

### UAA CLI
The Predix CLI supports the typical UAAC commands to manage clients and users but instead of targeting a UAA using the URL, you target using the UAA service instance name

```
NAME:
   predix uaa login - Login and target the specified Predix UAA instance
USAGE:
   predix uaa login [command options] UAA_INSTANCE CLIENT_ID [USERNAME]
OPTIONS:
   --ca-cert file                    Use the given CA certificate file to validate the target's SSL certificate
   --skip-ssl-validation             Do not attempt to validate the target's SSL certificate
   --secret secret, -s secret        secret for the client
   --scope scopes                    comma separated list of scopes to request
   --password password, -p password  User password
``` 