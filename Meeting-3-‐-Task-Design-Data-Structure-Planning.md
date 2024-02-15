- Wed, Feb 14
2) viewer
	1) homepage.html
	3) VFE - whole environment 
		1) each VFE has a map 
		2) each VFE is made up of multiple photosphere 360 images
	4) nav map
	5) base hot spot component
		1) icon - pin
		2) html link
		3) image
		4) video
		5) document (pdf?)
		6) popover element
		7) background audio 
			1) photospere
			2) individual hotspots

- [x] photosphere view with 360 image
- [ ] NEXT:  need to handle multiple photospheres with one VFE
- [ ] hot spots
	- popover
- [ ] homepage
- [ ] react tutorial (discord)

base popover component
- implement click
- implement after click = popover

hover component 
- change the hover name without changing the file name

Stylizing the photosphere components with MUI

one folder src
one file for each component

composition

data structure to represent the VFE
type of data structure that would will make in typescript
``` ts
// object
type VFE = {
	name: string, 
	map: map,
	photospere: photoshpere []
};

// object within VFE - you are here, hotspots, user navigation
type navMap = {
	src: string,
	hotspot: hotSpot2d [],
};

// object within VFE - 360 image
type photosphere = {
	id: string,
	src: string,
	hotspot: hotspot [],
	backgroundAudio: string,
};

// object within VFE - hotspot union data type
type hotSpotData = img | audio | video | url | doc | photosphereLink;

// image hotspot data 
type img = {
	tag: "img",
	src: string, 
	hotspot: hotSpot2d [],
}

// video hotspot data
type video = {
	tag: "video",
	src: string, 
}

// audio hotspot data 
type audio = {
	tag: "audio",
	src: string, 
}

// URL hotspot data 
type URL = {
	tag: "URL",
	src: string, 
}

// doc hotspot data 
type doc = {
	tag: "doc"
	content: string,
};

// photosphere hotspot data
type photosphereLink = {
	tag: "psLink",
	photosphereId: string,
}

// 2D hotspot object - on-click call back -> x, y
type hotSpot2d = {
	x: number;
	y: number,
	toolTip: string,
};

// 3D hotspot object - on-click call back -> pitch, yaw
type hotSpot3d = {
	pitch: number,
	yaw: number,
	toolTip: string,
};

```

- documentation
	- doc strings
	- README
	- Approvals
	- standardization: linter => prettier 
		- enable through gitHub actions

March 18th:
* deliverables/deadline for VFE simulation
* email Rick/doc
* mid-project presentation

June 7th:
* Final presentation

TASK PRIORITY LIST:
1) Data Structure (tandem)
2) homepage (tandem)
3) Documentation (as completed)
4) Background Audio for individual photosphere
5) Base hot spot 
	1) 2d (colored rectangle icon)
	2) 3d (icon)
6) Base pop over
	1) 2d (colored rectangle icon)
	2) 3d (icon)
7) Specialized hot spot/pop over
	1) img
	2) video
	3) audio
	4) URL
	5) doc
	6) photosphere link (after task 8)
8) multiple photosphere environment
9) navigation map 