[Done](Done)

# chocolate-bars TODO

- [x] make selection more obvious

- [x] auto select first

- [x] add loading indicator

* [x] responsive layout - images no rows?

* [x] add browse button (to right of title) -> select a folder

* [ ] add simple paging, so remove limit
- just divide images into groups of size 100 images
- link table at right of images
- auto select the 1st link (page)

- [ ] make input arg optional -> auto open browse

---
## more features

- [ ] add 'you tube full screen' overlay button to each image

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
