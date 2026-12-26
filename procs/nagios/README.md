nagios
======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-nagios
    : ${V:=x.y}

    [[ "$V" == "4.5" ]] && V=4.5.z
    [[ "$V" == "4.4" ]] && V=4.4.z

    PROCS=(nagios)
    INFO="Nagios (4.5 4.4)"
