fcgi
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-fcgi
    : ${V:=x.y}

    [[ "$V" == "2.4" ]] && V=2.4.z

    PROCS=(fcgi)
    INFO="fcgi (2.4)"
