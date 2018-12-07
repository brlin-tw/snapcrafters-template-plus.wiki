## Maintainence Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/the-unofficial-nano-text-editor/8872)
* [ ] [PTT #Linux](http://term.ptt.cc)
* [ ] [Ubuntu Forums](https://ubuntuforums.org)
* [ ] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant)
* [ ] [Ubuntu 正體中文站](https://www.ubuntu-tw.org)

## English ##
![Screenshot of the Snapped Application](https://cdn.staticaly.com/gh/Lin-Buo-Ren/nano-snap/24def40f/snap/local/screenshots/main-interface.png "Screenshot of the Snapped Application")

After days of development and testing, I am thrilled to announce that the unofficial packaging work of the GNU nano Text Editor has finally reached its release point.

<https://snapcraft.io/nano>

GNU nano is a small, friendly text editor inspired by Pico developed by Chris Allegretta et. al., it is a ncurses-based editor that features a GUI-like interface with feature toggles and a file browser, support for interactive search and replace (with regular expression), syntax highlighting with automatic file type detection, full internationalization, and more.

The main motivation of snapping GNU nano is that I'm a major fan of it and that it has a relatively fast release schedule(Ubuntu 16.04 ships 2.5.3, while it is already 3.2 now).  This snap features proper I18N and file auto-detection support, and a workaround to work with your personal nanorc file.

I have contacted the upstream and acknowledged that they are currently unwilling to maintain the snap, we are currently working closely to make this snap as fresh and original as it can be.  Enjoy!

### How to Install ###
```
# Install Snap #
sudo snap install nano

# Connect the Snap to Optional Interfaces #
## removable-media: For accessing files under `/media/*`, `/mnt/*` and `/run/media/*`
sudo snap connect nano:removable-media

```

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/nano-snap>
* Upstream project  
  <http://nano-editor.org>

### Support ###
Please refer our project's issue tracker  
<https://github.com/Lin-Buo-Ren/nano-snap/issues>

or create a new topic under `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過數週的開發與測試，我很高興地宣佈 GNU nano 純文字文件編輯器的非官方Snap軟體包的打包工作已經告一段落。

https://snapcraft.io/nano

GNU nano是一個由[Lead Developer]等人所開發的[Project Summary]，[insert introduction here]。

[Motivation of snapping the application]。[Additional information about the snap]。

我們目前正在讓這份成果貢獻至[Project]上游，應在近期內就會有結果，敬請[一同關注]()！

### 如何安裝 ###
```
# 安裝Snap軟體
sudo snap install _snap_name_

# 將Snap軟體連接到選用界面
## removable-media：用於存取位於 `/media/*` 與 `/run/media/*` 中的Git版控庫
sudo snap connect _snap_name_:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/_repo__owner_id__/_repo__id__>
* 上游專案  
  <https://example.com/upstream-project-url>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/_repo__owner_id__/_repo__id__/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
