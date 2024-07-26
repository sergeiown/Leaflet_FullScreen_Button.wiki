# [Leaflet FullScreen Button](https://github.com/sergeiown/Leaflet_FullScreen_Button)

A Leaflet plugin for creating a button control with the functionality to activate full-screen mode. Simple and straightforward. Does not contain anything superfluous except for convenient and necessary options.

## [Class Diagram](#class-diagram)

```mermaid
graph LR;
    A[FullScreenButton Class] --> B[Options]
    A --> C[Methods]
    A --> D[Event Handlers]
    A --> E[Styling]

    B --> B1[position: 'topleft']
    B --> B2[title: 'Toggle fullscreen']
    B --> B3[enterFullScreenIcon: null]
    B --> B4[exitFullScreenIcon: null]
    B --> B5[enterFullScreenTitle: 'Enter fullscreen mode']
    B --> B6[exitFullScreenTitle: 'Exit fullscreen mode']
    B --> B7[onFullScreenChange: null]
    B --> B8[showNotification: true]

    C --> C1[public methods]
    C1 --> C2[onAdd]
    C1 --> C3[onRemove]
    C1 --> C4[toggleFullScreen]

    C --> C5[private methods]
    C5 --> C6[_toggleFullScreenElement]
    C5 --> C7[_handleFullScreenChange]
    C5 --> C8[_preventF11Default]
    C5 --> C9[_updateIcon]
    C5 --> C10[_addEventListeners]
    C5 --> C11[_removeEventListeners]
    C5 --> C12[_throttle]
    C5 --> C13[_isFullScreen]
    C5 --> C14[_showNotification]

    D --> D1[fullscreenchange]
    D --> D2[keydown]

    E --> E1[.pseudo-fullscreen]
    E --> E2[.leaflet-control-fullscreen]
    E --> E3[.leaflet-control-fullscreen:hover]
    E --> E4[#map-notification]
```

## [API](#api)

| Option                    | Type       | Default                      | Description                                                                                  |
|---------------------------|------------|------------------------------|----------------------------------------------------------------------------------------------|
| `position`                | `String`   | `'topleft'`                  | Position of the button on the map.                                                           |
| `title`                   | `String`   | `'Toggle fullscreen mode'`   | The text of the button tooltip.                                                              |
| `enterFullScreenIcon`     | `String`   | `null`                       | Image path for the button to enter full screen mode. Can be specified in formats: PNG, JPEG, SVG, or other formats supported by the web browser. |
| `exitFullScreenIcon`      | `String`   | `null`                       | Image path for the button to exit full screen mode. Can be specified in formats: PNG, JPEG, SVG, or other formats supported by the web browser.  |
| `enterFullScreenTitle`    | `String`   | `'Enter fullscreen mode'`    | Prompt text for entering full-screen mode.                                                   |
| `exitFullScreenTitle`     | `String`   | `'Exit fullscreen mode'`     | The text of the prompt to exit full-screen mode.                                             |
| `showNotification`        | `Boolean`  | `true`                       | Indicates whether to display a notification when switching to full screen mode.              |
| `onFullScreenChange`      | `Function` | `null`                       | Callback function that is called when the fullscreen mode changes.                           |

| Method                        | Returns             | Description                                                                                                                                  |
|-------------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `toggleFullScreen(map: L.Map)`| `Promise<void>`     | Toggles the full screen mode state for the map. Uses different methods for requesting full screen mode depending on the browser.             | 


**[Copyright (c) 2024 Serhii I. Myshko](https://github.com/sergeiown/Leaflet_FullScreen_Button/blob/main/LICENSE)**
