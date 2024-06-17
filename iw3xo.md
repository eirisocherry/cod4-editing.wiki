### IW3XO v3483
- Better mod support  
- Properly supports 21:9 aspect ratio  
https://github.com/xoxor4d/iw3xo-dev/releases/tag/3483

### Old mvm launcher with fixed mvm_cam_export
https://t.me/ancient_storage/87  
Move to `iw3xo\bin`  

### Reshade
1. Place all reshade files and folders into `<cod4>\iw3xo\bin`  
2. Rename `d3d9.dll` to `reshade.dll`  
3. Change paths in `ReShade.ini` to `<cod4>\iw3xo\bin`  
IW3xo will always load reshade if its found within `iw3xo\bin`  

### Launch options (.bat)
Without MVM launcher:  
```
start iw3xo.exe +set fs_game "%modname%" +set load_iw3mvm 0 +set sv_punkbuster 0 +set cl_punkbuster 0 +set r_custommode "1920x1080" +set r_aspectratio 3 +set r_fullscreen 1 +set r_noborder 0
```
With MVM launcher:  
```
start iw3xo.exe +set fs_game "%modname%" +set load_iw3mvm 1 +set sv_punkbuster 0 +set cl_punkbuster 0 +set r_custommode "1920x816" +set r_aspectratio_custom 2.33333 +set r_aspectratio 4 +set r_fullscreen 0 +set r_noborder 0 +demo ignore_this_error
```