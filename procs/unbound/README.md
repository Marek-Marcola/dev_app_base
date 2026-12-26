unbound
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-unbound
    : ${V:="x.y"}

    [[ "$V" == "1.26" ]] && V="1.26.x"

    PROCS=(unbound)
    INFO="unbound (1.26)"
