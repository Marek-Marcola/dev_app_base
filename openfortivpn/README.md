openfortivpn
============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-openfortivpn
    : ${V:=x.y}

    [[ "$V" == "1.24" ]] && V=1.24.z

    PROCS=(openfortivpn)
    INFO="Openfortivpn (1.24)"
