bacnet-stack
============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-bacnet-stack
    : ${V:=x.y}

    [[ "$V" == "1.8" ]] && V=1.8.z

    PROCS=(bacnet-stack)
    INFO="Bacnet Stack (1.8)"
