# Setting up KaaS

For the *Kubernetes as a service* feature to function, you need to pick and configure 2 DNS entries on your DNS server
for each AZ and set those entries in your configuration file. You need to define those domains for every AZ that your
*superphenix-api* deployment controls.

```yaml
management:
  systemConfiguration:
    apps:
      superphenix-api:
        values:
          config:
            productsConfig:
              argoApp:
                kubernetes:
                  azDomains:
                    # add domains for all AZs which are controlled
                    # by this superphenix-api instance
                    local:
                      external: "%s.kaas.local.example.org"
                      internal: "azs.my-region.example.org"
```

## External domain

This *wildcard* domain serves to build the URLs used to talk to KaaS controlplanes. For each new cluster an ingress is created where the `%s` part is replaced by the cluster's ID.
The DNS record needs to point to the public IP of your AZ.

!!! tip "No DNS?"
    Use **[nip.io](https://nip.io)** against your AZ's public IP, for example `%s.1.2.3.4.nip.io`.

    If you only want to access controlplanes locally, you can use a local node IP, but beware of [current limitations](../../../operations/limitations.md#nat-gateway-traffic-to-its-host-node).

## Internal domain

This domain is used by the kubernetes nodes to find their controlplane, even if the cluster was migrated to another AZ (in case of disaster recovery). The DNS record consists of a list containing
the public IPs of all AZs in your region. The internal proxy running on each KaaS node will check all listed AZs and forward requests to the one listening for the corresponding *external domain*.

!!! tip "No DNS?"
    You can use **[nip.io](https://nip.io)** against your AZ's public IP, for example `local.1.2.3.4.nip.io`.  
    Using a local node IP is also possible, but beware of [current limitations](../../../operations/limitations.md#nat-gateway-traffic-to-its-host-node).

    If you have multiple AZ's, keep in mind that the disaster recovery function will not work in these configurations.
