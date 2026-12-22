# Freefall for Hyprland

Run `./Freefall` in this directory. If the original Freefall bar is already running, quit it from the tray first. The launcher uses the same local account and preferences as the packaged app. It skips the automatic update check to keep this custom build in place. Opening the standard `freefall` command still runs the packaged version.

- Drag the **ff.** mark to move the bar. Hyprland pins the window across workspaces on its monitor.
- Click the prompt to type. Press **Enter** or the up arrow to send.
- Use the microphone to choose voice input, then press play to start. When listening, click the waveform to mute or **Listening** to type.
- The square stops the session. Press **Esc** twice while the bar has focus for emergency stop.
- Open **…** for session controls, settings, and close. Switch between light and dark in **Settings → General**.

The app needs `hyprctl` to place its own window. To let Skydive type into other apps on Arch, install `wtype` with `sudo pacman -S wtype` or set up a running `ydotoold`. The launcher does not change system services or compositor configuration.

Keep the launcher and the bin directory together when moving this build.
