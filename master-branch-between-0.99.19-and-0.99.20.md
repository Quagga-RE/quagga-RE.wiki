```
master  summary
******* *******
37075da doc: add missing word
c31e572 doc: BGP route-flap dampening
3c9cfcd ospfd: remove useless RFC1583 check
83d1614 zebra: fix loss of metric for Linux routes
b69442d configure: dismiss libutil.h
5574999 isisd: fix crash on "no router isis" (BZ#536)
8998075 isisd: raise hello rate for DIS (BZ#539)
306ca83 isisd: include hash.h, not hash.c
2b43bf2 configure: fix FreeBSD header detection (BZ#408)
75d044d ospf6d: fix crash on filter-list handling (BZ#530)
5fdaa04 ospf6d: add lost lines to area config block
d68ab10 bgpd: consistent log msg format (BZ#565)
1212dc1 bgpd: add useful notification logs (BZ#616)
0ea968d bgpd: check LOCAL_PREF attribute flags (BZ#674)
2cfadf0 bgpd: check MULTI_EXIT_DISC attr flags (BZ#677)
9eba2ad bgpd: check ATOMIC_AGGREGATE attr flags (BZ#678)
6159928 configure: fix OpenPAM detection
b82cdeb delete CVS keywords
3a8c3dd lib: remove unused variable
ea40219 ospf6d: spelling
69bf3a3 lib: simplify interface of setsockopt_multicast_ipv4().
e0afa6f lib: fix omission in the previous commit to lib/sockopt.c
ee7e75d lib: futher simplification of setsockopt_ipv4_multicast()
10d04cd lib: use "protocol-independed API" from RFC3678, if that is available
05b7709 ospfd: sizing macros cleanup
87362ce ospf6d: address more trivial compiler warnings
7dbeea9 zebra: add missing includes
171c9a9 ospfd: use existing macro for consistency
7ccf5e5 bgpd: spelling
e6ec1c3 bgpd: spelling
bcc6c59 ospfd: spelling
eda3529 configure: test for glibc backtrace even without glibc.
51abba5 lib: provide more information in case of failed LOOKUP.
4b4e07d bgpd: don't be confused by "unspecific" subcode in the NOTIFY message.
52ecbbe ospfd: remove unused macro
3aad46b ospfd: fix regression in recent commit
```