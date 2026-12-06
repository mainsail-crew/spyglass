## v0.19.1 (2026-12-06)

### Fix

- import RTCIceGatherer only if webrtc is enabled (#192)

### Dependency Update

- Update aiortc requirement from ~=1.14.0 to ~=1.15.0 (#165)

## v0.19.0 (2026-07-12)

### Feat

- add ice servers to WebRTC (#155)
- add quality parameter for streams (#154)
- update default streaming endpoint urls (#149)
- lazy-start picamera2 encoders and camera to save idle CPU (#146)

### Fix

- log missing usb camera functions (#156)
- fix resolution parsing with upper x (#157)
- fix Readme to list correct command to list cameras (#150)

## v0.18.1 (2026-04-19)

### Fix

- remove exception on too high resolution (#142)
- fix type hint for camera_num (#141)
- add alias with hyphen instead of underscore for cli (#140)

## v0.18.0 (2026-01-20)

### Feat

- add device_path support (#128)

### Dependency Update

- Update aiortc requirement from ~=1.13.0 to ~=1.14.0 (#127)

## v0.17.1 (2025-10-07)

### Fix

- fix cors issues (#123)

### Dependency Update

- Update aiortc requirement from ~=1.9.0 to ~=1.13.0 (#114)
- Update setuptools requirement from ~=80.8.0 to ~=80.9.0 (#115)
- Update setuptools requirement from ~=80.7.1 to ~=80.8.0 (#113)
- Update setuptools requirement from ~=75.1.0 to ~=80.7.1 (#112)

## v0.17.0 (2025-05-04)

### Feat

- add software encoding for mjpg and jpeg (#105)

## v0.16.3 (2025-03-09)

### Fix

- fix --disable_webrtc to update the module variable correctly (#102)

## v0.16.2 (2025-02-26)

### Fix

- fix crash for picamera2 v0.3.23+ (#100)

## v0.16.1 (2025-02-24)

### Fix

- fix controls_style.css path to relative path in camera_options.py (#98)

## v0.16.0 (2025-02-24)

### Feat

- add WebRTC stream (#84)

## v0.15.0 (2024-08-14)

### Feat

- Add basic USB-Camera support (#10)

## v0.14.0 (2024-06-05)

### Feat

- Expand camera control ability (#14)

## v0.13.1 (2024-06-05)

### Fix

- **install**: fix missing directory during install (#73)

## v0.13.0 (2023-07-22)

### Feat

- add picamera2 tuning filters option (#55)

## v0.12.0 (2023-07-06)

### Feat

- Add compatibility with moonraker update manager (#54)

## v0.11.2 (2023-07-02)

### Fix

- fix url parsing (#53)

## v0.11.1 (2023-06-10)

### Fix

- URL routing to accept requests that contain unused parameters (#42)

## v0.11.0 (2023-03-19)

### Feat

- add exif based image rotation (#37)

## v0.10.3 (2023-03-05)

### Fix

- fix issue with python2 (#40)

## v0.10.2 (2023-02-19)

### Fix

- fix version project configuration

## v0.10.1 (2023-02-19)

### Fix

- build packages after version bump

## v0.10.0 (2023-02-19)

### Feat

- Restrict resolution to 1920x1920 (#31)
- Add testing to project (#7)
- add basic service and installer (#17)

## v0.0.0 (2023-02-02)

### Feat

- Improve project structure and setup (#4)

### Fix

- Fix vertical flip (#16)
- Make run.py executable
- Fix python version in GitHub actions

### Refactor

- Rename GitHub Action jobs (#6)
