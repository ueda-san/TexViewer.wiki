# How to use TexViewer

## Loading images

Open the image in the following way
* "Open File" in the context menu of the right-click
* Select a file from Explorer, etc. and drop it into the TexViewer window
* If TexViewer is set as the default app for the corresponding file extension, you can open the file by double-clicking it.
* If the image is copied to the clipboard, you can paste it with Ctrl-V .
* With an image open, pressing the left/right arrow keys (or up/down, Ctrl-P/Ctrl-N) will open images with the same extension in the directory sequentially.

## Basic operation

* Press and hold the mouse middle button while dragging to move the image.
* Use the mouse wheel to zoom in or out on the image.
* Use the mouse left button to select an area. Hover the cursor over the red dotted line of the selection to move or modify the selection area.
* Use the mouse right button to display the context menu.

## Command bar
<img alt="CommandBar" src="https://github.com/user-attachments/assets/3513f45b-75f4-4788-98a3-aa4b7338a0eb" width="30%">

* The title bar displays the file name and size.
* The command bar at the bottom of the window shows the coordinates and color of the pixel you're pointing at. During HDR display, all colors exceeding 1.0 are shown as FF, so use this as a rough reference only. (During HDR display, it appears blue.)
* When a selection is active, the top-left coordinates and size of the selection are displayed.
* The magnifying glass icon indicates the zoom level. (Clicking here returns to 100% view.)
* If the square icon (“Fit Image to Window”) is ON, the image will be displayed to fit the window size.
* Pressing "…" displays other menus: “Plugin Manager”, ‘Settings’, and “Help”.

## Context menu
<img alt="ContextMenu" src="https://github.com/user-attachments/assets/aa206436-dbc2-4bb0-a9cf-0c5c06e0bd5f" width="20%"> 
<img alt="ColorPicker" src="https://github.com/user-attachments/assets/072ea8f4-5ebd-482f-b33b-91856c196b1c" width="10%"> 
<img alt="Resize" src="https://github.com/user-attachments/assets/dad6bd93-bb0b-450b-8c64-a529cd5c0b5a" width="10%"> 
<img alt="ImageInfo" src="https://github.com/user-attachments/assets/ca3db2fa-7d7a-4a12-b9be-c71360857398" width="20%"> 

* **Color outside Image**  
Specify the color outside of the image.
* **Do not display checkerboard**  
Display transparent areas using the color outside the image instead of a checkerboard pattern.
* **Resize image**  
Resize images by percentage or pixel count. You can choose whether to keep the aspect ratio and specify the scaling filter to use.
* **Rotate image**  
Rotate the image clockwise by ninety degrees.
* **Flip image**  
Flip the image horizontally or vertically.
* **Image info**  
Displays image information. It is divided into three blocks: general information at the top, plugin information used for loading, and system information.
* **Animation**  
When opening an animated image, it stops/plays the animation. While paused, you can use the left/right arrow keys to advance frames. The title bar displays [Current Frame/Total Frames].
* **Crop selection area**  
Crop the range specified by the left button drag.
* **Mosaic selection area**  
Apply a mosaic to the range specified by the left button drag. The size of the mosaic can be changed on the settings screen.
* **Undo**  
Undo edits such as cutting or flipping. If undo is possible, an asterisk (*) will appear after the filename in the title bar.
* **Open file**  
Displays the file selection dialog. Multiple choices are also possible.
* **Save as**  
Save the file with a name. If there is no plugin available to save with the specified extension, an error will occur.  
When saving in a non-common format (other than png or jpeg), always verify that the file was saved correctly.

## Plugin Manager
<img alt="PluginManager" src="https://github.com/user-attachments/assets/9edd50ba-a0a7-41f3-847f-a49368a14777" width="30%">

* Each plugin supports the file extensions displayed in blue.
* Panels can be rearranged using drag-and-drop.
* The toggle button on the left side of each panel enables or disables it.
* If multiple plugins support the same file extension, the one at the top of the list takes precedence.

Plugins may cause variations in color tones. If any files display incorrectly, check “Image Info” to see which plugin loaded it, then try disabling that plugin or lowering its priority. Settings take effect even if the Plugin Manager remains open. (Note: If display improves, remember to save your settings; otherwise they will revert upon the next startup.)

→ [Additional Notes on Plugins](#additional-notes-on-plugins)

## Settings
<img alt="Settings" src="https://github.com/user-attachments/assets/94a19bbb-b15e-49d9-b5b2-66b9b4ac75d9" width="20%"> 

* **Show tutorial screen on startup.**  
When launching the app without specifying an image, a simple operation guide screen will appear. (Turn it off once you get used to it.)
* **Large images are displayed in a reduced size.**  
Images larger than 80% of the screen will be scaled down to approximately 80% for display.
* **Preserve pixel edges when zooming**  
No interpolation is performed during zooming. This is useful when you want to crop precisely or examine pixels in detail.
* **Display all Exif information**  
Display all Exif information. By default, only the main items are displayed.
* **Size of Mosaic**  
Adjust the mosaic size. Smaller images are recommended for smaller values, while larger images are recommended for larger values.
* **Handle alpha values**  
Select the alpha blending method → [Additional Notes on Alpha Blend](#additional-notes-on-alpha-blend)
    * Ignore  
    Treats alpha as 1.0
    * Linear space (correct way)  
    Performs linear transformation before alpha compositing. While this is the correct method according to specifications, it may produce different results than common viewers.
    * Gamma space (popular way)  
    Performs alpha compositing before linear transformation. Many viewers appear to display using this method.
* **Texture flipped vertically on load.**  
When handling upside-down textures due to drawing programs or authoring tools, check the extension you want to flip to load them upside-down. If the file contains upside-down information (like the basis or ktx2), it will display correctly without needing this check.

HDR Settings (When using an HDR display)

* **Display max Luminance**  
Specify the maximum brightness for the display. If automatic detection fails to obtain the correct setting, select it from the dropdown menu.  
(In my environment, I sometimes encountered strange values until I restarted the PC after changing the display settings.)
* **Tone map type**  
Select a tone mapping algorithm. Choose according to your preference.
* **Exposure compensation**  
If the image is too dark or too bright, you can adjust the exposure. Click the header to reset it to +-0.

# Appendix

## Additional Notes on Plugins

### MagickLoader
ImageMagick can read over 100 supported formats, though external programs may be required.  
For example, GhostScript is needed to read ps and pdf files, and JXRDecApp.exe is required to read JpegXR files.  
For details, please refer to https://imagemagick.org/script/formats.php.

### RGBArray Loader
Reads RGB(A) arrays without headers.  
Useful for displaying data exported during debugging or created with a binary editor.  
The filename must include widthxheight. For example, test1x2.bin indicates width 1, height 2.  
The byte size per pixel can be determined from the file size and pixel count:  
* 3 or 4 bytes: 8-bit RGB(A)
* 6 or 8 bytes: 16-bit RGB(A)
* 12 or 16 bytes: 32-bit float RGB(A)

It will be loaded as the corresponding format.

## Additional Notes on Alpha Blend
<img alt="RGB_gamma" src="https://github.com/user-attachments/assets/978b15d4-a6dd-46d7-b2bf-cf9c21e1f9df" width="20%"> RGBA(gamma) 
<img alt="RGB_linear" src="https://github.com/user-attachments/assets/0def6b7f-58c9-4c8a-89d4-83ac3ed5c177" width="20%"> RGBA(linear)

Both screenshots show the top row as RGBA(ff,ff,ff,ff) and the bottom row as RGBA(80,80,80,ff). (White example)  
The middle row is RGBA(ff,ff,ff,80). Which color do you think is correct?

I would prefer that 50% of ff be the same color as 80(left), but the correct one is the right one.

sRGB's 255 (1.0) remains 1.0 even when converted linearly. 50% of that is 128 (0.5). Converting that back to sRGB yields 188 (0.735), which is brighter than 128 (0.5).  
Other viewers like NVIDIA Texture Tool seem to convert in linear space, while PVRTexTool and Compressonator use gamma space. Incidentally, Windows Photos displays it around 144 (0.56) which is puzzling. When I asked ChatGPT, it suggested they might be approximating with gamma 2.0.

In TexViewer, you can choose the alpha value handling in settings between “Linear Space (correct way)” and “Gamma Space (popular way)”.  
(Due to processing constraints, the gamma space method uses approximate calculations, so there might be some error).

