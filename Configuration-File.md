Configuration file parameters:
```
Line 1: network name [net-main|net-dev|net-test]
Line 2: listening host port(127.0.0.1 9999)
Line 3: metachain path
Line 4: trusted bloсk hash (0x0000000000000000000000000000000000000000000000000000000000000000 for full blockchain)
Line 5: private key
Line 6...N: core list
```

Configuration File example:
```
net-main
111.222.111.222 9999
/data/chain
0000000000000000000000000000000000000000000000000000000000000000
0x30740123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
31.172.81.114 9999
```
Be attention Lines 2-5 must be replaced with user values.