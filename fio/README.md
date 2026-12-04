fio
===

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-fio
    : ${V:=x}

    [[ "$V" == "3" ]] && V=3.y

    PROCS=(fio)
    INFO="Fio (3)"
