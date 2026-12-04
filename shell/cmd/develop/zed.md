# zed
ref:
- [Zed on Linux](https://zed.dev/docs/linux#other-ways-to-install-zed-on-linux)

## 插件
1. ruff

## setting
`~/.config/zed/settings.json`:
```json
{
  "ui_font_size": 16,
  "buffer_font_size": 16,
  "theme": {
    "mode": "system",
    "light": "One Dark",
    "dark": "One Dark"
  },
  "lsp": {
    "gopls": {
      "initialization_options": {
        "gofumpt": true,
        "buildFlags": [
          "-v"
        ]
      }
    }
  },
  "languages": {
    "Python": {
      "language_servers": ["!pylsp", "pyright", "ruff"],
    },
    "Go": {
      "format_on_save": "on",
      "formatter": "language_server"
    }
  },
  "proxy": "127.0.0.1:20171"
}
```

> 仅用pylsp, 占用cpu太高. `pyright + ruff`首次检查耗时过长, 需等待. ruff目前提示不如pyright好用, 因此排后面.

## FAQ
### 修改theme
`ctrl-k ctrl-t`

推荐主题: Andromeda

### debug
`zed --foreground`

### update
菜单栏->Open Command Palette->`auto update: check`

### [添加proxy](https://github.com/zed-industries/zed/discussions/7525)
```bash
# vim ~/.config/zed/settings.json
{
    ...
    "proxy" : "socks5://127.0.0.1:20170"
}
```

### 查看zed extensions
`ctrl-shift-x`

### [failed to spawn command "~/.local/share/zed/languages/pylsp/pylsp-venv/bin/pylsp"](https://github.com/zed-industries/zed/issues/21452)
**不推荐使用pylsp, cpu占用太高, 改为pyright/ruff**

zed原生支持python, 不知为什么没有`~/.local/share/zed/languages/pylsp/pylsp-venv/bin/pylsp`

当前解决方法, 自行安装pylsp:
```bash
cd ~/.local/share/zed/languages/pylsp
rm -rf pylsp-venv
virtualenv pylsp-venv
source pylsp-venv/bin/activate
pip install "python-lsp-server[all]"
```

### 安装或更新
`curl -f https://zed.dev/install.sh | sh`

安装或更新使用相同的命令.

### log位置
`/home/chen/.local/share/zed/logs`, 包括crash log

### [`"Aquire image error A host memory allocation has failed" when opening editor`](https://github.com/zed-industries/zed/issues/42164)
现象: 执行二进制后没有任何提示就退出

根源: `env |grep so`:`LD_PRELOAD=/usr/NX/lib/libnxegl.so`(from nomachine, in `/etc/xdg/plasma-workspace/env/nx-sourceenv.sh`), 图形渲染驱动被劫持

### vscode + go无法跳转`This file may be excluded due to its build tags; try adding "-tags=<build tag>" to your gopls "buildFlags" configuration`
使用了build tags, 需要gopls支持才能跳转

解决方法:
1. 创建`.zed/settings.json`

    ```json
    {
      "lsp": {
        "gopls": {
          "initialization_options": {
            "buildFlags": ["-tags=gui"],
          },
        },
      },
    }
    ```
1. 重启gols

    - 在 zed 左下角工具栏找到"闪电"图标, 通过它重启gopls, **推荐**
    - 按下 Ctrl + Shift + P 打开命令面板, 再输入并执行：editor: restart language server

ps: 启用tags和非启用tags的文件gols是互斥识别的