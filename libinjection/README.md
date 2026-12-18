libinjection
============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-libinjection
    : ${V:=x.y}

    [[ "$V" == "4.0" ]] && V=4.0.z

    PROCS=(libinjection)
    INFO="libinjection (4.0)"
