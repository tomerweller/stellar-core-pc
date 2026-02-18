## Pseudocode: stellar-core/src/overlay/PeerBareAddress.cpp

Represents a peer network address as an IPv4 IP string
and port. Supports construction from raw IP, from XDR
PeerAddress, and from a string with DNS resolution.

### constructor (empty)

```
PeerBareAddress():
  mType = EMPTY
  mPort = 0
  mStringValue = "(empty)"
```

### constructor (ip, port)

```
PeerBareAddress(ip, port):
  GUARD ip is empty
    → error "Cannot create with empty ip"

  mType = IPv4
  mIP = ip
  mPort = port
  mStringValue = "{ip}:{port}"
```

### constructor (PeerAddress)

```
PeerBareAddress(pa):
  GUARD pa.ip.type != IPv4
    → error "IPv6 addresses not supported"

  mType = IPv4
  mIP = format("{}.{}.{}.{}",
    pa.ip.ipv4[0], pa.ip.ipv4[1],
    pa.ip.ipv4[2], pa.ip.ipv4[3])
  mPort = pa.port
  mStringValue = "{mIP}:{mPort}"
```

### resolve

```
resolve(ipPort, app, defaultPort):
  "parse with regex:
   ^(d.d.d.d|hostname)(:port)?$"
  GUARD regex does not match ipPort
    → error "Cannot parse peer address"

  if match[1] (numeric IP) matched:
    resolveFlags = numeric_host
    toResolve = match[1]
  else:
    resolveFlags = v4_mapped
    toResolve = match[2]  (hostname)

  resolver = TCP resolver on app worker IO context
  results = resolver.resolve(toResolve, resolveFlags)
  GUARD resolution error
    → error "Could not resolve: {message}"

  ip = ""
  for each endpoint in results:
    if endpoint.address is IPv4:
      ip = endpoint.address as string
      break

  GUARD ip is empty
    → error "Could not resolve: no IPv4 found"

  port = defaultPort
  if match[3] (port) matched:
    parsedPort = parse match[3] as integer
    GUARD parsedPort <= 0 or parsedPort > 65535
      → error "port out of range"
    port = parsedPort

  ASSERT: ip is not empty
  ASSERT: port != 0

  → PeerBareAddress{ip, port}
```

### toString

```
toString():
  → mStringValue
```

### isPrivate

```
isPrivate():
  addr = parse mIP as IPv4 address
  GUARD parse error                → false

  val = addr as unsigned long
  if (val >> 24) == 10:            → true   // 10.x.y.z
  if (val >> 20) == 2753:          → true   // 172.[16-31].x.y
  if (val >> 16) == 49320:         → true   // 192.168.x.y
  → false
```

### isLocalhost

```
isLocalhost():
  → mIP == "127.0.0.1"
```

### operator==

```
operator==(x, y):
  if x.mIP != y.mIP:    → false
  if x.mPort != y.mPort: → false
  → true
```

### operator<

```
operator<(x, y):
  if x.mPort < y.mPort: → true
  if x.mPort > y.mPort: → false
  → x.mIP < y.mIP
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 140    | 72         |
| Functions     | 8      | 8          |
