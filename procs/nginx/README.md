nginx
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-nginx
    : ${V:=x.y}

    [[ "$V" == "1.31" ]] && V=1.31.z
    [[ "$V" == "1.29" ]] && V=1.29.z

    : ${V_MODSECURITY:=x.y.z}
    : ${V_MODSECURITY_NGINX:=x.y.z}
    : ${V_MODULE_DAV_EXT:=x.y.z}
    : ${V_MODULE_FANCYINDEX:=x.y.z}
    : ${V_MODULE_HEADERS_MORE:=x.y.z}

    PROCS=(nginx)
    INFO="nginx (1.31 1.29)"
