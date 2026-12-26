iperf
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-iperf
    : ${V:=x}

    [[ "$V" == "3" ]] && V=3.y

    PROCS=(iperf)
    INFO="Iperf (3)"
