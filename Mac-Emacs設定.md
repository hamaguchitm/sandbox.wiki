####構成
~/.emacs を削除  
~/.emacs.d/init.el を作成  
~/.emacs.d/elisp に設定ファイルを追加していく  

####基本設定
~/.emacs.d/init.el
```~/.emacs.d/init.el
;; load-path
(let ((default-directory (expand-file-name "~/.emacs.d/elisp")))
  (add-to-list 'load-path default-directory)
  (if (fboundp 'normal-top-level-add-subdirs-to-load-path)
      (normal-top-level-add-subdirs-to-load-path)))
;;
(load "myconfig")
```

~/.emacs.d/elisp/myconfig.el
```~/.emacs.d/elisp/myconfig.el
;; 日本語IM用の設定
(setq default-input-method "MacOSX")

;; 日本語の設定（UTF-8）
(set-language-environment 'Japanese)
(prefer-coding-system 'utf-8)

;; 起動時の画面はいらない
(setq inhibit-startup-message t)

;; 警告音もフラッシュも全て無効
(setq ring-bell-function 'ignore)

;; バー
;;; メニューバーを消す
(menu-bar-mode -1)
;;; ツールバーを消す
(tool-bar-mode -1)

;; 行番号表示
(global-linum-mode t)

;; 画面設定
(if window-system (progn 
(add-to-list 'default-frame-alist '(foreground-color . "gray"))  ;; 文字色
(add-to-list 'default-frame-alist '(cursor-color . "gray90"))    ;; カーソル色
(add-to-list 'default-frame-alist '(background-color . "black")) ;; 背景色
(add-to-list 'default-frame-alist '(alpha . 85))                 ;; 透明度
(add-to-list 'initial-frame-alist '(top . 10))    ;; 画面Y位置
(add-to-list 'initial-frame-alist '(left . 10))   ;; 画面X位置
(add-to-list 'initial-frame-alist '(width . 120)) ;; 画面幅
(add-to-list 'initial-frame-alist '(height . 60)) ;; 画面高
))

;; '¥' を入力したら '\' となるように
(define-key global-map [?¥] [?\\])

;; バックアップ、オートセーブ
(setq make-backup-files nil)
(setq auto-save-default nil)
```

###scala-mode
ここからダウンロードして、~/.emacs.d/elisp に配置  
<https://github.com/hvesalai/scala-mode2>

~/.emacs.d/init.el に以下の記述を追加
```~/.emacs.d/init.el
(require 'scala-mode2)
```
