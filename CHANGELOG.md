# Changelog

## main

- go version bump to 1.27.5
- update golang.org/x/net to 0.64.0
- fix a data race between queries and zone refreshes, which could mix two versions of a zone in one answer (#154)
- fix a deadlock: a zone refresh during the lookup of a CNAME whose target isn't in the same zone could block all queries until a restart
- stop resolving an external ALIAS target after 4 seconds and answer SERVFAIL; it could take a minute when the resolver didn't reply
- retry a lost packet, or try the next nameserver, after 1.3 seconds instead of 5 when resolving an external ALIAS target

## 1.9.0

- bump CoreDNS 1.15.0, which needs go 1.26; build with go 1.26.11
- move to dnsimple-go v10 (from v1.7.0); the plugin uses the same calls, so no code changes beyond the import path
- update grpc, quic-go, golang.org/x/crypto, golang.org/x/net, miekg/dns and golang.org/x/oauth2 to their latest versions, which clears the open security alerts
- CoreDNS 1.15 changes some answers (a self-referencing CNAME returns an empty answer instead of repeating the CNAME, and a CNAME to a missing name carries the SOA in the authority section instead of the NS records) and drops the `type` label from `coredns_dns_request_duration_seconds`

## 1.8.0

- go version bump to 1.25.2
- bump CoreDNS 1.14.2
- migrate Docker release workflow from Buildx/QEMU to Depot
- other dependency updates

## 1.7.0

- go version bump to 1.24.11
- bump CoreDNS 1.13.1
- other dependency updates

## 1.6.0

- go version bump to 1.24.7
- bump CoreDNS 1.12.4
- other dependency updates

## 1.5.0

- go version bump to 1.24.4
- bump CoreDNS 1.12.2
- other dependency updates

## 1.4.0

- go version bump to 1.23.4
- dependency updates + streamlining docker image release process

## 1.3.0

- This release bumps the go version to 1.23.
- Dependency updates

## 1.2.0

NOTES:

This release fixes our docker image release process.

## 1.1.0

NOTES:

- This release bumps the go version to 1.21.
- Dependency updates tracking the latest version of CoreDNS.

## 1.0.0

FEATURES:

- The plugin now supports the setting of `client_dns_resolver` to override the DNS resolver used for DNSimple API endpoints. This is useful when running CoreDNS as the DNS resolver for the host. Format is `ADDRESS:PORT`. (#25)

ENHANCEMENTS:

- Enforce the presence of the `access_token` and `account_id` parameters in the configuration whether supplied by environment variables or directly in config, we raise an error if they are found missing. (#24)

## 1.0.0-rc.1

FEATURES:

- The plugin allows for zones managed at DNSimple to be loaded and served by CoreDNS.
- The plugin supports all records types supported by DNSimple. This includes the custom record types such as `ALIAS`, `POOL` and `URL`.

NOTES:

This is the first release of the plugin.
Please read the [README](./README.md) for more information on how to use the plugin and the [CONTRIBUTING](./CONTRIBUTING.md) guide if you want to contribute to the plugin.
