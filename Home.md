[Done](Done)

# chocolate-bars TODO

* [x] setup infra

* [x] scan a folder of images and present a browsable summary

* [x] show image thumbnail (via sharp)

* [x] limit to 100 images

* [x] optimize - resize 1 image at a time

* [x] add grid structure to dynamic HTML (~~react~~)

* [ ] sort images smallest first (perf) then by filename

* [ ] show histogram (bars background!)
- avg of rgb
- later: filter radio all/r/g/b

* [ ] show additional image properties such as file size, image size

* [ ] show exif tags where available (JPEG files)

* [ ] add paging, so remove limit

* [ ] add browse button -> select a folder

* [ ] test from cli, as global install (need to run electron)

* [ ] how to run with electron, as single command `chocolate-bars` ?
- could run electron as new process from in node cli 
- see example! 
https://gist.github.com/etpinard/26731a74bd746bc471ffeeafdc58612b

---
## future

* [ ] ? add searching - at least by filename

* [ ] view switch to master / detail - master is just grid of images

* [ ] add react

* [ ] package properly
https://github.com/iRath96/electron-react-typescript-boilerplate

https://electron-react-boilerplate.js.org/docs/en/packaging

* [ ] target multiple platforms via travis
https://www.electron.build/multi-platform-build
