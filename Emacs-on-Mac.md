###MacでGNU emacsをターミナルから起動させる

1./usr/local/binにスクリプトを配置
/usr/local/bin/emacs
```
#!/bin/sh
/Applications/Emacs.app/Contents/MacOS/Emacs "$@"
```
2./etc/pathsでpathの優先順位を変更
変更前
```
/usr/bin
/bin
/usr/sbin
/sbin
/usr/local/bin
```

変更後
```
/usr/local/bin
/usr/bin
/bin
/usr/sbin
/sbin
```

(2015.01.14 OS X 10.9.5)