c-icap-server
=============

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-c-icap-server
    : ${V:=x.y}

    [[ "$V" == "0.6" ]] && V=0.6.z

    V_ICAP_MODULES=x.y.z

    PROCS=(c-icap-server)
    INFO="c-icap-server (0.6)"
