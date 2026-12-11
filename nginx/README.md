nginx
=====

Build
-----
adev env:

    # cat /usr/local/etc/adev.d/a-nginx
    : ${V:=x.y.z}

    : ${V_MODSECURITY:=x.y.z}
    : ${V_MODSECURITY_NGINX:=x.y.z}
    : ${V_MODULE_DAV_EXT:=x.y.z}
    : ${V_MODULE_FANCYINDEX:=x.y.z}
    : ${V_MODULE_HEADERS_MORE:=x.y.z}

    PROCS=(nginx)
