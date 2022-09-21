The specific save path (app_path) diff osx.

## Ex
- osx: 
    - ./fyne-cross/dist/darwin/demo.app/Contents/MacOs/app
    - ./fyne-cross/dist/darwin/demo.app/Contents/Resources/log
- win: 
    - ./fyne-cross/dist/windows/app.exe
    - ./fyne-cross/dist/windows/Resources/log


## win log
```
time="2022-09-21 11:17:58" level=info msg="Load font setting from: resources/fonts/STHeiti Light.ttc" func=appconsole/module.LoadFont file="appconsole/module/load_fonts.go:42"
time="2022-09-21 11:17:58" level=info msg="env: prod" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:76"
time="2022-09-21 11:17:58" level=info msg="commit_code: e4db989fc4b5f08483cede8c5fdfa53b3a74ff62" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:77"
time="2022-09-21 11:17:58" level=info msg="version: v0.1.11" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:78"
time="2022-09-21 11:17:58" level=info msg="build_time: 2022-09-21 11:17:58" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:79"
time="2022-09-21 11:17:58" level=info msg="app_path: C:\\Users\\astra\\Downloads\\fyne-cross\\dist\\windows-amd64" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:80"
time="2022-09-21 11:17:58" level=info msg="fyne_storage_root_path: C:/Users/astra/AppData/Roaming/fyne/app.console.demo" func="appconsole/config.(*EnvConfig).Show" file="appconsole/config/config.go:81"
```
