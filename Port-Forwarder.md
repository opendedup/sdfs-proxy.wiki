# Proxy Port Forwarder:
The Portforwarder functionality enables the SDFS proxy to redirect to multiple backend sdfs volumes. This will allow for one externally open tcp port on an sdfs server and multiple backend sdfs volumes behind it.

# Quickstart
go run sdfsproxy -listen-port localhost:16442 -pf-config pfconfig.json -s

# Config
To enable this feature pf-config command line parameter must be populated with a config. Below is a sample config
`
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
`
|

