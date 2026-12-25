# DualCam Try

A single file browser trial for DualCam. Open `index.html` over HTTPS on a recent iPhone, iPad, Android phone, or desktop browser.

## What it does

- Asks for camera and microphone permission with `getUserMedia`.
- Live preview with front and rear camera flip.
- Portrait, Landscape, or Both picker. Both is the default.
- One take can produce a 1080x1920 portrait video and a 1920x1080 landscape video, with sound, using centered cover crop canvas streams.
- Photo button works while the preview is live and during recording, using the same crop logic.
- Results appear under Your take with Save to Photos / Download buttons. On iPhone and iPad this uses the system share sheet when file sharing is available, so Save Video or Save Image can put files in Photos. Other browsers get a direct download.
- Nothing is uploaded. Files stay on the device until saved or shared.

## Honest limits

- This browser trial uses one camera at a time. The native DualCam app is front plus rear together.
- Camera, microphone, recording, and share sheet behavior need a real phone test over HTTPS. Desktop testing cannot prove iOS behavior.
- Older browsers without `MediaRecorder` or canvas `captureStream` can still take photos if the camera starts, but video recording will show a clear unsupported message.

## Pricing note on the page

Planned launch pricing only, with no checkout: free download, 7 day full free trial, then $10.99 one time lifetime unlock for DualCam premium, no subscription, no auto charge, coming with the App Store launch. The web trial is live now; the native app remains in prototype, with device testing next.

## Publishing note

Built and tested locally only. A coordinator reviews and publishes this folder, for example as a GitHub Pages site under the abrarai-dev account. No external assets or CDN links are used, so the folder can be published as is.
