chrony
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-chrony
    : ${V:=x}

    [[ "$V" == "4" ]] && V=4.y

    PROCS=(chrony)
    INFO="chrony (4)"
