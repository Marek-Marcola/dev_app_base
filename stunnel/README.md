stunnel
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-stunnel
    : ${V:=x}

    [[ "$V" == "5" ]] && V=5.y

    PROCS=(stunnel)
    INFO="Stunnel (5)"
