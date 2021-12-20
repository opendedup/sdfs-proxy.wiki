# Proxy Port Forwarder:
The Portforwarder functionality enables the SDFS proxy to redirect to multiple backend sdfs volumes. This will allow for one externally open tcp port on an sdfs server and multiple backend sdfs volumes behind it.

# Quickstart
go run sdfsproxy -listen-port localhost:16442 -pf-config pfconfig.json -s

# Config
To enable this feature pf-config command line parameter must be populated with a config. Below is a sample config
```
{
    "forwarders" : [
        {
            "address" : "sdfs://localhost:6442"
        },
        {
            "address" : "sdfs://localhost:6443"
        },
        {
            "address" : "sdfs://localhost:6444"
        }

    ]
}
```
The syntax is as follows for the config
|name | required|  description|
|------|-----|-----|
|forwarders |  A  list of backend volumes to forward traffic to|

Forward Instance Syntax
|name | default value | required |description|
|------|------|-----|-----|
|pwd | none | false| password for backend volume|
|user| none | false | user for backend volume|
|local-auth| none | false | password for local authentication |
|trust-all | false | false | will trust any server certs for the backend volume |
|mtls | false | false | will use mtls to connect to the backend volume |
|root-ca| none | required if mtls set to true | the local path to the root ca cert required for mutual tls|
|mtls-key| none | required if mtls set to true | the local path to the client key required for mutual tls|
|mtls-cert| none | required if mtls set to true | the local path to the client cert required for mutual tls|
|dedupe| false | false | if set to true, enables deduplication within the proxy for forwarded connections|

