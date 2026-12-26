fcgiwrap
========

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-fcgiwrap
    : ${V:=x.y}

    [[ "$V" == "1.1" ]] && V=1.1.z

    V_FCGI=x.y.z

    PROCS=(fcgiwrap)
    INFO="fcgiwrap (1.1)"
