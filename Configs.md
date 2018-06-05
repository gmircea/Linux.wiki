## MC

* safe delete
* Lynx-like motion

## Terminator

Terminator supports tabs. Tab header height is sometimes considered too big. This can be fixed with gtk styling. From version 1.9 Terminator uses gtk+ 3, so that configuration can be done in ~/.config/gtk-3.0/gtk.css. The items to customize are 'notebook tab', 'notebook tab button'. (note that this affects other gtk3 applications, too).

Example config:
```
~/.config/gtk-3.0/gtk.css
notebook tab {
  min-height: 0;
  padding-top: 2px;
  padding-bottom: 2px;
}

notebook tab button {
  min-height: 0;
  min-width: 0;
  padding: 1px;
  margin-top: 1px;
  margin-bottom: 1px;
}
```

## Thunar

To execute sh scripts from thunar:
```
xfconf-query --channel thunar --property /misc-exec-shell-scripts-by-default --create --type bool --set TRUE
```
View it with `xfce4-settings-editor`