# Lookup Modes

## External Mode with External DNS Resolver

Also known as non-iterative mode, this mode queries a nameserver and returns whatever response it provides. This is the same as `dig`'s default operation:

```zsh
dig -t A google.com
```

```zsh
; <<>> DiG 9.10.6 <<>> -t A google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30495
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             175     IN      A       142.251.46.206

;; Query time: 36 msec
;; SERVER: 1.1.1.1#53(1.1.1.1)
;; WHEN: Mon Jan 06 20:55:08 MST 2025
;; MSG SIZE  rcvd: 55
```

And with `zdns`

```zsh
zdns A google.com
```

```zsh
{"name":"google.com","results":{"A":{"data":{"additionals":[{"flags":"","type":"EDNS0","udpsize":1232,"version":0}],"answers":[{"answer":"142.250.191.78","class":"IN","name":"google.com","ttl":268,"type":"A"}],"protocol":"udp","resolver":"1.1.1.1:53"},"duration":0.048203125,"status":"NOERROR","timestamp":"2025-01-06T20:56:02-07:00"}}}
00h:00m:00s; Scan Complete; 1 names scanned; 20.34 names/sec; 100.0% success rate; NOERROR: 1
```

You'll notice that both of the above query against the resolver, `1.1.1.1`. This is because both `zdns` and `dig` use the contents of our `/etc/resolv.conf`, where the OS stores the configured DNS recursive resolver, to decide which resolver to query.

```zsh
$ cat /etc/resolv.conf
...
nameserver 1.1.1.1
```

`zdns` by default will attempt to use the DNS resolvers specified in `/etc/resolv.conf`, if this exists.

### Querying Cloudflare's Recursive Resolver

You may wish to use specific nameservers. If you wanted to query agaisnt Google's recursive resolvers, you can use the following:

```zsh
zdns A yahoo.com --name-servers="8.8.8.8,8.8.4.4"
```

### Querying a `.com` Authoritative Nameserver

We can also use `--name-servers` to query an arbitrary nameserver, in this case a `.com` authoritative NS.

```zsh
zdns A google.com --name-servers="a.gtld-servers.net"
```

```zsh
{"name":"google.com","results":{"A":{"data":{"additionals":[{"answer":"2001:4860:4802:34::a","class":"IN","name":"ns2.google.com","ttl":172800,"type":"AAAA"},{"answer":"216.239.34.10","class":"IN","name":"ns2.google.com","ttl":172800,"type":"A"},{"answer":"2001:4860:4802:32::a","class":"IN","name":"ns1.google.com","ttl":172800,"type":"AAAA"},{"answer":"216.239.32.10","class":"IN","name":"ns1.google.com","ttl":172800,"type":"A"},{"answer":"2001:4860:4802:36::a","class":"IN","name":"ns3.google.com","ttl":172800,"type":"AAAA"},{"answer":"216.239.36.10","class":"IN","name":"ns3.google.com","ttl":172800,"type":"A"},{"answer":"2001:4860:4802:38::a","class":"IN","name":"ns4.google.com","ttl":172800,"type":"AAAA"},{"answer":"216.239.38.10","class":"IN","name":"ns4.google.com","ttl":172800,"type":"A"},{"flags":"","type":"EDNS0","udpsize":4096,"version":0}],"authorities":[{"answer":"ns2.google.com.","class":"IN","name":"google.com","ttl":172800,"type":"NS"},{"answer":"ns1.google.com.","class":"IN","name":"google.com","00h:00m:00s; Scan Complete; 1 names scanned; 14.26 names/sec; 100.0% success rate; NOERROR: 1
ttl":172800,"type":"NS"},{"answer":"ns3.google.com.","class":"IN","name":"google.com","ttl":172800,"type":"NS"},{"answer":"ns4.google.com.","class":"IN","name":"google.com","ttl":172800,"type":"NS"}],"protocol":"udp","resolver":"192.5.6.30:53"},"duration":0.068504875,"status":"NOERROR","timestamp":"2025-01-06T20:59:34-07:00"}}}
```

## Iterative

When performing large-scale resolution of many names, some recursive resolvers may rate-limit you. Thus, having `zdns` perform it's own name resolution can be faster in addition to exposing the lookup process.

This is very similiar to `dig`'s `+trace` functionality:

```zsh
dig -t A google.com +trace
```

```zsh
zdns A google.com --iterative
```

```zsh
$ zdns A google.com --iterative

{"name":"google.com","results":{"A":{"data":{"answers":[{"answer":"142.250.191.46","class":"IN","name":"google.com","ttl":300,"type":"A"}],"protocol":"udp","resolver":"216.239.38.10:53"},"duration":0.463401959,"status":"NOERROR","timestamp":"2025-01-06T20:31:53-07:00"}}}
00h:00m:01s; 1 names scanned; 1.00 names/sec; 100.0% success rate; NOERROR: 1
00h:00m:01s; Scan Complete; 1 names scanned; 0.68 names/sec; 100.0% success rate; NOERROR: 1
```

You'll notice that this `--iterative` query looks almost identical to the External query above. `zdns` did perform it's own recursion, but it's only showing the final result from one of the Google NSs.

To see the lookup process run:

```zsh
zdns A google.com --iterative --result-verbosity=trace | jq
```

You should now see the result of each step of the resolution process.

As an illustrative example, let's take the resolution for `google.com`.

1. Query a random `.` (root) nameserver (NS) for `google.com`, get back a list of `.com` NSs.
2. Query a random `.com` NS for `google.com`, get back a list of `google.com` NSs.
3. Query a random `google.com` NS, should get an authoritative answer.

If during this process a NS times out or returns an error, `zdns` will use a `--retry` to query a random, unqueried NS.

But what if you want to see what *all nameservers* in the iterative process have for a name? Where `--iterative` will only query one root, one `.com` server, and one `google.com` server (assuming no timeouts, connectivity issues, etc.), if you want to see what all servers have then you'll want to use `--all-nameservers`.

## `--all-nameservers`

The behavior of `--all-nameservers` depends on if it's being used in combination with `--iterative` or not.

### External `--all-nameservers`

When used in external mode, `--all-nameservers` will have ZDNS query each nameserver specified with `--name-servers`.

For example:

```zsh
zdns A google.com --all-nameservers --name-servers="1.1.1.1,1.0.0.1"| jq
```

```zsh
{
  "name": "google.com",
  "results": {
    "A": {
      "data": [
        {
          "additionals": [
            {
              "flags": "",
              "type": "EDNS0",
              "udpsize": 1232,
              "version": 0
            }
          ],
          "answers": [
            {
              "answer": "142.250.191.78",
              "class": "IN",
              "name": "google.com",
              "ttl": 215,
              "type": "A"
            }
          ],
          "protocol": "udp",
          "resolver": "1.1.1.1:53"
        },
        {
          "additionals": [
            {
              "flags": "",
              "type": "EDNS0",
              "udpsize": 1232,
              "version": 0
            }
          ],
          "answers": [
            {
              "answer": "142.250.191.78",
              "class": "IN",
              "name": "google.com",
              "ttl": 217,
              "type": "A"
            }
          ],
          "protocol": "udp",
          "resolver": "1.0.0.1:53"
        }
      ],
      "duration": 0.105779458,
      "status": "NOERROR",
      "timestamp": "2025-01-06T20:48:47-07:00"
    }
  }
}
00h:00m:01s; 1 names scanned; 1.00 names/sec; 100.0% success rate; NOERROR: 1
00h:00m:01s; Scan Complete; 1 names scanned; 0.90 names/sec; 100.0% success rate; NOERROR: 1
```

You can see the each of `1.1.1.1` and `1.0.0.1` were both queried for google.com.

### Iterative `--all-nameservers`

When combined with `--iterative --all-nameservers`, `zdns` queries every NS in the resolution tree once.
Taking `google.com` as our example, `zdns` will query each root server for `google.com` which should return a referral to all the `.com` nameservers.
After recording the response of each root server, `zdns` will then query each `.com` server for `google.com`, hopefully getting all authoritative `google.com` nameservers.
Querying these should provide authoritative responses for the query and the process will end.

<img width="702" alt="all-nameservers" src="https://github.com/user-attachments/assets/4d059518-234a-45b4-8f9e-d77c26e417d3" />

For example:

```zsh
zdns A google.com --all-nameservers --iterative | jq > all_nameservers.output
```

This will produce a large amount of output, and it's recommended to view the output with a text editor that will let you collapse sections of the JSON output to enhance readability.
