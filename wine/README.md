wine
====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-wine64
    : ${V:="x"}

    [[ "$V" == "12" ]] && V="12.y"
    [[ "$V" == "11" ]] && V="11.y"

    PROCS=(wine64)
    INFO="wine64 (12 11)"
