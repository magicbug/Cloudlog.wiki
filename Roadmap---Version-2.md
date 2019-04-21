This document outlines changes and features that need to be put on the roadmap for version 2 release.. at the moment there's no date to when this might happen but this is the aims.

### General Housekeeping
* Upgrade to the latest codeigniter version _**Done**_
* Switch to bootstrap3 UI framework
* On remaking interfaces remove unwanted JS and code.

### User Interface
* **Convert to the latest version of bootstrap** - In parts this requires a complete rewrite of some of the interface elements but I think it's important to do it.
* Design for mobile, all aspects must be responsive if possible.

### Database

Sticking with HRDs old Schema for now till a future release which might support both.

### API

At the moment we have a pretty poor API for interacting with Codeigniter, this needs to be improved so that any application can add/edit/delete/view QSOs via a REST interface.

### General data logging

Amateur radios becoming a lot more automated in some respects, APRS, WSPR etc are always transmitting data. Would be nice to explore a method of storing packets so that its logged in case you need to find out what and when you was transmitting.

* Explore third-party APIs
* See if this could be integrated into the main API in Cloudlog.

### Stats

* General overhaul, decide whether to stay with Google Charts or move to something else.
* Add Charts for QSLing - paper, lotw, eqsl.

### Plugins

* [Morris.js](http://www.oesmith.co.uk/morris.js/index.html) for Graphs this plugin includes all the major times of charts one would ever require.
* [Sparklines](http://omnipotent.net/jquery.sparkline/) nice method of showing small line graphs could be interesting for dashboard.
* [Bootstrap Switch](http://www.bootstrap-switch.org/) - Nice set for designing on and off buttons could be good for hardware interaction.
* [DropzoneJS](http://www.dropzonejs.com/) - to handle uploading of files e.g ADIFs, Images, Audio
* [wysihtml5](https://github.com/jhollingworth/bootstrap-wysihtml5/) - replacement to Markdown for notes.
* [Datepicker](http://www.eyecon.ro/bootstrap-datepicker/) - possible replacement for picking dates within Cloudlog
* [Slider](http://www.eyecon.ro/bootstrap-slider/) - I think this has more application for hardware control but its a nice UI addon.
* [Easy Pie Charts](http://rendro.github.io/easy-pie-chart/) - This could be used for a more public display event driven display.


### Desktop Apps

These items really need to be able to run on all platforms.

* Rig and Hardware control based off the other REST Hardware page in the wiki
* Desktop application that monitors .adi files and periodically uploads QSOs via the API. 