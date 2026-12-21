proj
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-proj
    : ${V:=x.y}
    : ${D:=/opt/local}

    [[ "$V" == "9.9" ]] && V=9.9.z

    PROCS=(proj)
    INFO="proj (9.9)"
