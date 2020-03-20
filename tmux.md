# centos 安装 2.8 版本
> https://gist.github.com/pokev25/4b9516d32f4021d945a140df09bf1fde
```bash
sh -c "$(curl -fsSL https://gist.github.com/pokev25/4b9516d32f4021d945a140df09bf1fde/raw/d7b391ab715890ab8312c8b2c59798e3b0852645/install-tmux.sh)"
```

# 鼠标模式
```
# 鼠标支持
# 2.1 以下版本
# set -g mouse-resize-pane on
# set -g mouse-select-pane on
# set -g mouse-select-window on
# set -g mode-mouse on

# 2.1 以上版本
set -g mouse on
```
# 粘贴复制
## item 配合鼠标复制到系统剪贴板
> https://stackoverflow.com/questions/12287432/how-to-copy-to-system-clipboard-from-tmux-output-after-mouse-selection
holding down the Option key while dragging the mouse to make selection.

# fzf 集成