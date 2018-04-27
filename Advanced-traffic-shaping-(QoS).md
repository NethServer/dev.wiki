## Goal

Improve current QoS implementation for better incoming and outgoing bandwidth control.
The new implementation should at least have the same features of the old one.
A commonly requested feature is also to limit and reserve the bandwith for specific host or protocol, examples:
- 1Mb/s reserved for VoIP
- 10Mb/s maximum speed for HTTP downloads

## Steps 

- [ ] Replace Shorewall `Simple` traffic shaping with external script
- [ ] Use tc-gen to create QoS rules
- [ ] Create a default set of rules for commonly used TCP TOS
- [ ] Add support for rules using on markers
- [ ] Add support for rules using NDPI markers

## References

- https://github.com/hkbakke/tc-gen

