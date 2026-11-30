# Place view

## Build requirements

The Tauri app requires Rust 1.92 or newer.
Linux dialogs use XDG Desktop Portal and require a compatible portal service.

## iOS display

The iOS app hides the system status bar while a webcam is fullscreen.
Closing the viewer or leaving the place page restores the status bar.
Viewer controls respect the device safe areas.

In the places list, scrolling down hides the bottom navigation.
Scrolling up or returning to the top shows the bottom navigation.
The map and desktop navigation remain unchanged.

## TODO

Use [Windy API](api.windy.com) to retrieve `urls.provider`

Try to add RoundShot webcams: possible to get images from the [download link](https://tignes.roundshot.com/download/83387935/?path=val-claret).

Try to add [Webcam HD](https://m.webcam-hd.com/praboure/front-de-neige) that may be [Trinum](https://www.trinum.com/ibox/ftpcam/mega_praboure_front-de-neige.jpg)?

What about Viewsuft?
