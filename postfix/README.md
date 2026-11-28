postfix
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-postfix
    : ${V:=x.y}

    [[ "$V" == "3.11" ]] && V=3.10.z
    [[ "$V" == "3.10" ]] && V=3.10.z

    PROCS=(postfix)
    INFO="Postfix (3.11 3.10)"
