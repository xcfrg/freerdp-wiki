# FAQ

## Smartcard logon

See https://www.hardening-consulting.com/en/posts/20231004-smartcard-logon.html for a guide.

## Connect takes a very long time (~1 minute)

1. there are entries like `[07:00:01:911] [1076502:00106d17] [ERROR][com.winpr.sspi.Kerberos] - [kerberos_AcquireCredentialsHandleA]: krb5glue_get_init_creds (Cannot find KDC for realm "YY" [-1765328230])` ?

-> check your `/etc/krb5.conf`.
FreeRDP now supports kerberos authentication and from bug reports we know that there are a lot of systems with broken `KDC` entries that are not reachable around.
* Remove these entries and the kerberos connect will fail fast and you will no longer see such delays.
* if you do not use kerberos anywhere else you can also just remove the file (an empty configuration is fine for `FreeRDP`) (best rename the file so you can switch back if you should need it again)

-> There was a report that `DNS` with HighAvailability broker setups is not kerberos friendly, see https://github.com/FreeRDP/FreeRDP/issues/6508

-> If nothing else helps you can try `/auth-pkg-list:!kerberos,!u2u` (or `'/auth-pkg-list:!kerberos,!u2u'` if you need to escape `!`)

In any case:
* If you configured this yourself or your admin, check your kerberos configuration!
* If you use defaults provided by your distribution file bug reports, this is not acceptable behavior for a kerberos (default) configuration.

## Windows 7 (ERRCONNECT_TLS_CONNECT_FAILED)

Windows 7 uses outdated `sha1` hash for certificates. This is disabled by modern linux systems, so you can not connect with a failure of `ERRCONNECT_TLS_CONNECT_FAILED`

* Try adding `/tls:seclevel:0` to lower the `OpenSSL` security level enough for the connection to work

### Troubleshooting

If you have issues and the above fix does not help try to check if your `openssl` can connect to the target with
```
openssl s_client -connect server.name:3389
```

if that command fails to establish a connection it might be due to:
1. No network connection between the host and target
1. No `RDP` server running on the target (or blocked by firewall rules)
1. No common ciphers supported (for example, the server uses outdated `TLS 1.0` while you are on latest & greatest `SSL` which do no longer allow `TLS 1.0`)

## Microsoft Entra ID (Azure AD)

### Logging in with an Entra ID account

1. Username and password: prefix the username with `.\AzureAD\`, e.g. `/u:".\AzureAD\user@org.com"`. See https://github.com/FreeRDP/FreeRDP/issues/5972
2. Microsoft Entra authentication: use `/sec:aad`

### Azure Virtual Desktop (AVD)

First you need to get the rdpw file from the webportal, see https://github.com/FreeRDP/FreeRDP/issues/13094#issuecomment-5058825883

Then connect with `sdl-freerdp <file.rdpw> /gateway:type:arm` and one of the login methods above.

## FreeRDP shipped with my distribution is rather old - is there a recent version?

The FreeRDP team provides a Flatpak with the latest release and nightly builds for some distributions, see [PreBuilds](PreBuilds.md). Otherwise you will need to build from source, see [Compilation](Compilation.md).

## I am experiencing severe audio lag when viewing multimedia content.

Use the `/sound:latency:X` argument to specify the audio latency. X is in milliseconds.
