openssh
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-openssh
    : ${V:=x}

    [[ "$V" == "10" ]] && V=10.y

    PROCS=(openssh)
    INFO="openssh (10)"
