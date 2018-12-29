[Done](Done)

# chocolate-bars TODO

- [x] fix: pager buttons do not scroll - could make them double up - `D:/Dropbox/Photos/tempToSort/2018_Romainia-big-camera`

- [x] up page size to 80 ~~40 or 60~~

- [x] resize: check if newer image already in tmp

- [x] refactor - especially `renderer.ts`

- [x] use latest `tslint-config-standard-sr` - Greenkeeper should find it ...

- [ ] make input arg optional -> auto open browse

---
## more features

- [ ] fix orientation (need to read exif, and re-load the image)

- [ ] listen for delete key
- [ ] multi select, 'Move' button -> moves to folder, refreshes

---
## future

* [ ] add advanced paging (by dates)
- get mod time of all images (use exif if available - but perf!)
- page by time range - div N sections make labels from moment.js
- N = 12 ? (or less if less images)
- cloud of 'date' tags at right of images

* [ ] ? add searching - at least by filename

* ~~view switch to master / detail - master is just grid of images~~

* [ ] add react

* [ ] package properly
https://github.com/iRath96/electron-react-typescript-boilerplate

https://electron-react-boilerplate.js.org/docs/en/packaging

* [ ] target multiple platforms via travis
https://www.electron.build/multi-platform-build
