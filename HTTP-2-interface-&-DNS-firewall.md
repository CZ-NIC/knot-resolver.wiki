Knot Resolver 1.0 brought a lot of possibilities, but also unnecessary complexity in some places. Take for example the forking model. You can ask the daemon to fork itself into N independent processes, which is gives you more performance, great. But now you have N daemons to worry about, pushing N metrics and having N configuration interfaces. Next version fixes that, you can now run expressions over all workers:

```bash
$ nc -U tty/*
> map 'worker.id'
[1] => 0
[2] => 2
[3] => 1
```

Modules like `stats` leverage that and aggregate metrics from all workers before pushing, and leader worker is the only one pushing them. Spoiler - this is how forked mode looks like on web interface, leader process can now see workers:

![](https://cloud.githubusercontent.com/assets/139311/16609024/6bc03636-4305-11e6-90f0-bf812eaaa881.gif)

The forked mode now works on OS X, older Linux and BSDs too if you [run under supervisor](http://knot-resolver.readthedocs.io/en/latest/daemon.html#running-supervised) that manages open sockets.

## HTTP/2 interface

There is a new quite exciting module relying on worker IPC - an HTTP/2 interface. It supports TLS with ephemeral certificates by default, websockets, reprioritisation, push, and all that stuff. While TTY control is akin to getting *"root shell"* to daemon, this gives other modules the power to export fine-grained control to functionality over RESTful APIs. For example, allow user *X* to add only firewall rules only for destination IP assigned to him, or let user *Y* enable prefetching on selected zones. Modules can expose RESTful API in a few lines of code - see [examples in the documentation](http://knot-resolver.readthedocs.io/en/latest/modules.html#http-2-services).

```bash
$ curl -k https://localhost:8053/stats | jq .
{
  "worker.queries": 7620,
  "answer.nxdomain": 595,
  "answer.noerror": 5811,
  ...
}
```

The HTTP/2 interface also has endpoint for exposing streaming websockets from modules, can listen on split public-facing and internal-facing interfaces and more - read the [docs and examples](http://knot-resolver.readthedocs.io/en/latest/modules.html#id8).

### Prometheus

In addition to graphite module, the HTTP/2 also exports metrics endpoint for [Prometheus](https://prometheus.io) pull-style metrics. Great for setting up alerts!

```bash
$ curl -k https://localhost:8054/metrics
# TYPE worker_queries counter
worker_queries 7660.000000
# TYPE answer_nxdomain counter
answer_nxdomain 595.000000
# TYPE worker_rss counter
worker_rss 135393280.000000
...
```

### Web interface

The HTTP/2 module effectively deprecates the previous *tinyweb* experiment. Compared to that - other modules can add components on page, all static assets are served from memory (nothing touches disk), it's very efficient. The page is built with [Bootstrap3](http://getbootstrap.com) and bundles several libraries for graphing and input, although nothing prevents you from rolling [React](https://facebook.github.io/react/) components in own modules.

It has interactive dashboard with metrics, up to 120 datapoints is kept in server for short-term history purposes (for more, you should use either [Graphite-compatible](http://knot-resolver.readthedocs.io/en/latest/modules.html#graphite-module) TSDB or [Prometheus](http://knot-resolver.readthedocs.io/en/latest/modules.html#enabling-prometheus-metrics-endpoint)).

![Metrics graph](https://cloud.githubusercontent.com/assets/139311/16609021/6bb86190-4305-11e6-8c6d-8844e064b91c.gif)

The HTTP/2 module supports newer [MaxMind DB](http://dev.maxmind.com/geoip/geoip2/geolite2/) format (GeoIP2/GeoLite2), including cities. You can now see which authoritatives is resolver choosing and observe latency.

![Cities](https://cloud.githubusercontent.com/assets/139311/16609023/6bbe61b2-4305-11e6-986c-cf91c5ce0fff.gif)

## DNS Firewall

The 1.0 introduced [policy & views](http://knot-resolver.readthedocs.io/en/latest/modules.html#query-policies) modules. The 1.1 builds on top of that and expands it with an iptables-like interface over it for easy filtering - the [DNS firewall](http://knot-resolver.readthedocs.io/en/latest/modules.html#dns-application-firewall).

```lua
> daf.add 'qname = example.com deny'
> daf.add 'qname ~ %w+.example.com AND src = 192.0.2.0/24 deny'
```

It can however do much more than block, drop or force TCP. For example rerouting address ranges found in answers elsewhere - this example rewrites every `A` record matching `192.0.2.0/24` to `127.0.0.x`. This is superuseful in blocking malicious IP ranges, regardless of their domain name.

```lua
> daf.add 'src = 127.0.0.0/8 reroute 192.0.2.0/24-127.0.0.0'
```

Another thing it can do is to rewrite specific records. Following will rewrite all `AAAA example.com` records with `::1`, effectively blocking whole domains. The rule is also source-subnet specific, it will only apply for queries coming from localhost.

```lua
daf.add 'src = 127.0.0.0/8 rewrite example.com AAAA ::1'
```

### Forwarding & mirroring

It can also forward queries matching given pattern to another recursor, or mirror part of traffic to given address. This could be used to sniff part of queries and send them to traffic analysis appliance, that could in turn automatically generate rules to mitigate attacks.

```lua
> daf.add 'qname = nic.cz forward 8.8.4.4`
> daf.add 'qname ~ %w+.example.com mirror 192.168.1.2'
```

The firewall rules trigger either before resolving query or after resolution, this way it never polutes resolver cache so it's safe to add, suspend and delete rules in real time. The module has RESTful interface too, and more - peek at [the documentation](http://knot-resolver.readthedocs.io/en/latest/modules.html#id9).

There is also a web interface for managing these rules, it's super easy to add new rules and track matches.

![](https://cloud.githubusercontent.com/assets/139311/16609022/6bbc4c10-4305-11e6-95bb-76c3a7e9309c.gif)

The firewall module ties everything from inter-worker IPC to HTTP/2 together into a nice and useful package.  Thanks to LuaJIT, the rules are compiled into filter functions, and then in turn compiled to machine code during execution for very efficient filtering, which is something that wouldn't be possible in statically compiled language.

There you have it, that's HTTP/2 and DNS Firewall in the 1.1 release. See the [Knot Resolver modules](http://knot-resolver.readthedocs.io/en/latest/modules.html) documentation for examples, guides and documentation. If you're a package maintainer, be sure to check the module pages for dependencies (the excellent [lua-http](https://luarocks.org/modules/daurnimator/http) and optional [lua-mmdb](https://luarocks.org/modules/daurnimator/mmdblua)).

As always, Knot Resolver respects *"batteries included, but optional"* philosophy. Everything described here is optional and is not loaded at all unless specifically configured.
