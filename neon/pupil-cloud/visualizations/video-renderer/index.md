# Video Renderer

<Youtube src="MknNurPSX5Q"/>

The Video Renderer allows you to download scene videos with customizable overlays of eye tracking data.

The following configuration options are currently available:

- **Gaze Visualisation**: When enabled, a gaze marker will be overlayed on the video. You can customize the type (cross/ circle), size, stroke width, color and transparency of the overlay in the "Edit" menu.

- **Fixation Visualisation**: When enabled, the fixation scanpath will be overlayed on the video, similarly you can modify the appearance of the fixation, show the active one only, or enable/disable the history display, as well as modify its appearance (circles, line color, and alpha values). You can also toggle the display of fixation IDs.

- **Eye Video Overlay**: When enabled, the eye video will be overlayed on the scene video. You can customize the size and position of the overlay in the video canvas, drag and drop it, or resize it from its corners. You can also change its alpha value in the "Edit" menu.

- **Undistort Video**: When enabled, the generated video will be "undistorted". This means that the slight fish-eye effect that is visible in the scene video will be removed.

In the advanced settings, you can limit the rendering to subsections of your recordings by specifying start and end [Events](../../events/index.md).

## Export Format

The export will have one folder per recording using the following naming scheme:
`<recording name>-<start of recording ID>`

Each folder will contain the rendered video sections of the respective recording. The video files are named
`<beginning of section ID>_<start time>-<end time>.mp4`
where the times are in seconds relative to the recording start.
