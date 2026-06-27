## Chromium

120.0.6099.207

**password store**

```
$ cat ~/.local/share/applications/chromium.desktop
# suppress auto detection of password store
[Desktop Entry]
Version=1.0
Name=Chromium Web Browser
GenericName=Web Browser
Exec=env DBUS_SESSION_BUS_ADDRESS=none /usr/bin/chromium %U
StartupNotify=true
Terminal=false
Icon=chromium
Type=Application
Categories=Network;WebBrowser;
MimeType=application/pdf;application/rdf+xml;application/rss+xml;application/xhtml+xml;application/xhtml_xml;application/xml;image/gif;image/jpeg;image/png;image/webp;text/html;text/xml;x-scheme-handler/http;x-scheme-handler/https;
Actions=new-window;new-private-window;

[Desktop Action new-window]
Name=New Window
Exec=/usr/bin/chromium

[Desktop Action new-private-window]
Name=New Incognito Window
Exec=/usr/bin/chromium --incognito
$
```

## System Settings

For Intel® GMA series GPUs you may want to disable the compositor.

**Compositor**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Compositing: ☑ Enable on startup