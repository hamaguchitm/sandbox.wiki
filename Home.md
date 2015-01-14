## MacでGNU emacsをターミナルから起動させる
###1./usr/local/binにスクリプトを配置

/usr/local/bin/emacs
```
#!/bin/sh
/Applications/Emacs.app/Contents/MacOS/Emacs "$@"
```

###2.pathの優先順位を変更
/etc/pathsを書き換える

元々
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