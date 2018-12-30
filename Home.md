[Done](Done)

# chocolate-bars TODO

---
# favourite images (like Picasa)

- [x] star a photo when selected or expanded
- store stars in sqlLite in that folder - or json
- [x] add key support when expanded: left, right, space/* = star/unstar
- [x] move starred to ...

- [x] investigate/fix errors with `ImageFinder` trying to load moved file - causes only 1 page to show after move starred - not waiting for fs.rename ?

- [x] do not reset page index on moved starred

- [ ] fix: reading the JSON at same time as writing

---
## maintenance

- [x] avoid adding 1st page button until adding 2nd

- [x] add keyword electron

- [ ] make input arg optional -> auto open browse

- [ ] perf: stagger image rendering: q of groups - via yield?

---
## more features

- [ ] ?(dangerous!) listen for delete key

- [ ] support image types other than JPG - especially `TIFF, PNG`

- [ ] fix orientation (need to read exif, and re-load the image) [works auto when viewed in new window] 

- [ ] ?(stars makes this obsolete) multi select, 'Move' button -> moves to folder, refreshes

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
