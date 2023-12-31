# NAME

dnstxt - prints the TXT record of fqdn

# SYNOPSIS

**dnstxt** *fqdn*

# DESCRIPTION

**dnstxt** prints the TXT record of *fqdn* on a single line. If there is
no TXT record, **dnstxt** prints a blank line.

Normally **dnstxt** exits 0. If **dnstxt** encounters a temporary
problem that prevents it from determining the TXT record, it prints an
error message and exits 111. It also exits 111 if it is not able to
write the ip address to descriptor 1.

# SEE ALSO
[dnsip(1)](https://github.com/indimail/tinydnssec/wiki/dnsip.1),
[dnsname(1)](https://github.com/indimail/tinydnssec/wiki/dnsname.1),
[dnsmx(1)](https://github.com/indimail/tinydnssec/wiki/dnsmx.1),
[dnsipq(1)](https://github.com/indimail/tinydnssec/wiki/dnsipq.1),
[dnsqr(1)](https://github.com/indimail/tinydnssec/wiki/dnsqr.1),
[dnsq(1)](https://github.com/indimail/tinydnssec/wiki/dnsq.1),
[dnstrace(1)](https://github.com/indimail/tinydnssec/wiki/dnstrace.1)
http://cr.yp.to/djbdns.html
