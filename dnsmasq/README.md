dnsmasq
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-dnsmasq
    : ${V:=x}

    [[ "$V" == "2" ]] && V=2.y

    PROCS=(dnsmasq)
    INFO="Dnsmasq (2)"
