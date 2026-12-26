openfortivpn
============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-openfortivpn
    : ${V:=x.y}

    [[ "$V" == "1.24" ]] && V=1.24.z

    PROCS=(openfortivpn)
    INFO="openfortivpn (1.24)"
