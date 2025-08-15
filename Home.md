Home
qiwentaidi edited this page on Feb 28 · [26 revisions](https://github.com/qiwentaidi/Slack/wiki/Home/_history)
## 支持的平台
Windows 10/11 AMD64/ARM64 /br
MacOS 10.13+ AMD64 /br
MacOS 11.0+ ARM64 /br
Linux AMD64/ARM64 /br
## 运行代码 /br
### 安装依赖 /br
Go 1.23+ /br
Node.js 18+ /br
Wails 2.92 go install github.com/wailsapp/wails/v2/cmd/wails@v2.9.2 /br
Linux /br
build-essential /br
libgtk-3-dev /br
libpcap-dev /br
libwebkit2gtk-4.0-dev or libwebkit2gtk-4.1-dev /br
Note /br

新版Linux安装libwebkit2gtk-4.1-dev编译应用时需要增加 -tags webkit2_41/br

## Windows/br
[[gcc](https://github.com/niXman/mingw-builds-binaries/releases)](https://github.com/niXman/mingw-builds-binaries/releases)/br
Mac
xcode-select（已默认安装）/br
## 编译/调试/br
`git clone https://github.com/qiwentaidi/Slack.git && cd Slack

wails dev # 调试模式运行/br

wails build # 编译应用 文件存在于build/bin路径下/br

wails build -debug -devtools # 编译可开启调试模式应用`
Mac build dmg/br
`# 需要先编译完Slack.app/br
brew install create-dmg/br

create-dmg --volname "Slack" --window-pos 200 120 --window-size 800 400 --icon-size 100  --icon "Slack.app" 200 190 --app-drop-link 600 185 --hide-extension "Slack.app" --volicon build/bin/Slack.app/Contents/Resources/iconfile.icns  "Slack.dmg" build/bin/Slack.app`