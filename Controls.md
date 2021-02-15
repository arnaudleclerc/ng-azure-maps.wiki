## Add controls

Compass, pitch, style and zoom controls have their own directive, each of them accepting a position binding.

```
<azure-map>
  <map-zoom-control position='top-left'></map-zoom-control>
  <map-pitch-control position="top-right"></map-pitch-control>
  <map-compass-control position="bottom-left"></map-compass-control>
  <map-style-control position="bottom-right"></map-style-control>
</azure-map>
```

![Controls](https://raw.githubusercontent.com/arnaudleclerc/ng-azure-maps/master/assets/controls/controls.png) 

### Scalebar Control

A Scalebar control can also be added using the `map-scalebar-control` directive. This control is not provided directly by the `azure-maps-control` package, so its script directly on your Angular application. You can use the `scripts` array on `angular.json` to do so, for example : 

```
"scripts": ["projects/sample-map-with-controls/src/azure-maps-scale-bar-control.min.js"]
```

You can found the script on the [GitHub repository for the scalebar](https://github.com/Azure-Samples/azure-maps-scale-bar-control). 
Once the script is included, you can use the `map-scalebar-control` directive as follows : 

```
<azure-map>
  <map-scalebar-control position='bottom-left' units="metric"></map-scalebar-control>
</azure-map>
```
