## Description

A `GmapsContextMenu` displays clickable text options in a popup window above the mouse right click location. The content area (options) is configured with JSON. While it is based on an [InfoWindow](https://developers.google.com/maps/documentation/javascript/infowindows), it does not have a tapered stem.

Typically you will attach a context menu to a map, but you can also attach context menus to circles, markers, and other shapes.

## GmapsContextMenu class
`GmapsContextMenu` class

An overlay that looks like a bubble and is often connected to the map or a marker.

### Constructor
| Constructor | Detail |
| ---- | ---- |
| GmapsContextMenu | GmapsContextMenu([map, opts]) <br><br> **Parameters**: <br> <ul><li>**map**: google.maps.Map _required_</li><li>**opts**: GmapsContextMenu options _optional_</li></ul> |

### Methods
| Method | Detail |
| ---- | ---- |
| registerFor | Registers the element for both opening and closing the context menu |
| registerOpenFor | Registers the element to open the context menu on `rightclick` |
| registerCloseFor | Registers the element to close the context menu on `click` | 
| updateOptions | Rebuilds the context menu content |
| close | Closes the context menu |

## GmapsContextMenu options
Object used to define the properties that can be set on a GmapsContextMenu.

| Property | Detail |
| ---- | ---- |
| registerOpenForMap _optional_ | **Type**: boolean _optional_ <br> **Default**: true <br><br> Whether this context menu should be opened by the map on `rightclick`. |
| registerCloseForMap _optional_ | **Type**: boolean _optional_ <br> **Default**: true <br><br> Whether this context menu should be closed by the map on `click`. |

## GmapsContext object
Meta object that stores each of the `GmapsContextMenu`s and provides additional option(s).

```js
GmapsContext.setSetting("setting", "value");
```

| Setting | Detail |
| ---- | ---- |
| registerCloseForEverything | **Type**: boolean _optional_ <br> **Default**: true <br><br> Registers every `GmapsContextMenu` made to be closed on `click` by every map, marker, shape referenced in every other `GmapsContextMenu`. When enabled, this allows every open context menu to close when a `click` occurs outside every open context menu. | 