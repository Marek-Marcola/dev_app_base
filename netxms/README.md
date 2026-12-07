netxms
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-netxms
    : ${V:=x}

    [[ "$V" == "7" ]] && V=7.y.z
    [[ "$V" == "6" ]] && V=6.y.z

    PROCS=(netxms)
    INFO="NetXMS (7 6)"
