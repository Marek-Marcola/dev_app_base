frr
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-frr
    : ${V:=x.y}

    [[ "$V" == "10.7" ]] && V=10.7.z

    : ${V_LIBYANG:=x.y.z}

    PROCS=(frr)
    INFO="frr (10.7)"
