ssldump
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-ssldump
    : ${V:=x}

    [[ "$V" == "2" ]] && V=2.y
    [[ "$V" == "1" ]] && V=1.y

    PROCS=(ssldump)
    INFO="ssldump (2 1)"
