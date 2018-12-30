[Home](Home)

# DONE

_Done items are moved to here._

* [x] setup infra

* [x] scan a folder of images and present a browsable summary

* [x] show image thumbnail (via sharp)

* [x] limit to 100 images

* [x] optimize - resize 1 image at a time

* [x] add grid structure to dynamic HTML (~~react~~)

* [x] sort images smallest first (perf) then by filename

* [x] show histogram (bars background!)
- avg of rgb
- later: filter radio all/r/g/b

* [x] show additional image properties such as file size, image size

* [x] show exif tags where available (JPEG files)

* [x] test from cli, as global install (need to run electron)

* [x] how to run with electron, as single command `chocolate-bars` ?
- could run electron as new process from in node cli 
- see example! 
https://gist.github.com/etpinard/26731a74bd746bc471ffeeafdc58612b

- [x] make selection more obvious

- [x] auto select first

- [x] add loading indicator

* [x] responsive layout - images no rows?

* [x] add browse button (to right of title) -> select a folder

* [x] add simple paging, so remove limit
- just divide images into groups of size 100 images
- link table at right of images
- auto select the 1st link (page)

- [x] add 'you tube full screen' overlay button to each image

- [x] fix: pager buttons do not scroll - could make them double up - `D:/Dropbox/Photos/tempToSort/2018_Romainia-big-camera`

- [x] up page size to 80 ~~40 or 60~~

- [x] resize: check if newer image already in tmp

- [x] refactor - especially `renderer.ts`

- [x] use latest `tslint-config-standard-sr` - Greenkeeper should find it ...

--- 

# favorite images (like Picasa)

- [x] star a photo when selected or expanded
- store stars in sqlLite in that folder - or json
- [x] add key support when expanded: left, right, space/* = star/unstar
- [x] move starred to ...

- [x] investigate/fix errors with `ImageFinder` trying to load moved file - causes only 1 page to show after move starred - not waiting for fs.rename ?

- [x] do not reset page index on moved starred

---
