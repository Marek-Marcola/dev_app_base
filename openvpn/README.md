openvpn
=======

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-openvpn
    : ${V:=x.y}

    [[ "$V" == "2.7" ]] && V=2.7.z

    PROCS=(openvpn)
    INFO="OpenVPN (2.7)"
