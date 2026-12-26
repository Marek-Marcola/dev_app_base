cups
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-cups
    : ${V:=x.y}

    [[ "$V" == "2.4" ]] && V=2.4.z

    PROCS=(cups)
    INFO="CUPS (2.4)"
