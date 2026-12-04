# Loading and saving a plugin from a file

A plugin does not have to ship with Hemiola to be used. You can load a plugin JSON file into the app, try it against your instrument, and keep it: once saved, Hemiola loads it at every start, exactly like the plugins that come with the app.

None of this asks you to register anywhere.

## 1. Load the file

1. Connect the target MIDI device.
2. Long-press the Config Tool icon.
3. Confirm the Hemiola Plugin Developer Mode dialog.
4. Choose the plugin JSON file.

Hemiola checks the file before using it: it must be valid JSON, describe a complete plugin, and build without errors. A file that fails is refused with a dialog that names the problem; nothing is loaded.

A valid file opens in **sandbox mode**: the plugin is drawn for the connected device, and the MIDI it would send is collected in a queue at the bottom of the screen instead of going out.

## 2. Try it

In sandbox mode:

- incoming MIDI from the device reaches the plugin as usual
- outbound MIDI is appended to the queue, where you can read and edit it
- `Send` transmits the queued messages to the device
- `Clear` empties the queue
- `Auto-Send To Device` sends each captured message as it is produced, so that the plugin behaves as it will once saved
- the file is watched: saving it in your editor reloads the plugin; `Reload now` does the same on demand
- `Exit` leaves sandbox mode

`Auto-Send To Device` is available to everyone who has confirmed Developer Mode in the current session. Start with the queue: read what the plugin is about to send before letting it reach an instrument.

## 3. Save it

`Save Locally` keeps the plugin on the device.

From then on:

- Hemiola loads it at every start, after the plugins included with the app and the ones received through content updates
- it is used automatically for any device whose name matches its `triggers`
- if its `slug` is the same as a plugin included with the app, **yours wins**
- the device name is followed by `(Local)`, so you can always tell which plugin is in use
- content updates never touch it

After saving you can leave sandbox mode: the device is matched again and gets the saved plugin, now sending MIDI directly.

To update a saved plugin, load the new file and press `Save Locally` again: the plugin with the same `slug` is replaced.

A plugin is refused, and nothing is saved, when:

- the file is not a valid plugin
- it has `"enabled": false` (it would never be loaded: set it to `true` first)
- its `slug` contains anything but lowercase letters, digits, `_` and `-`, or does not start with a letter or a digit

## 4. List and remove

Saved plugins are listed in **Preferences → Local Plugins**. The section appears as soon as there is at least one.

`Remove` deletes the saved plugin from the device. If the app includes a plugin with the same `slug`, that one is used again.

## 5. Backup and reset

- A backup file made from **Preferences → Backup** contains the saved plugins, whole. Restoring it on another device saves them there; the confirmation shown before the restore says how many plugins the file carries.
- A factory reset deletes the saved plugins together with everything else.

## Where the files are

Each saved plugin is one file, `<slug>.json`, in a folder named `user_plugins` inside the app's own data directory. The folder is private to the app: use `Save Locally` and `Remove` rather than editing it by hand. A file in that folder that is not a valid plugin is ignored.

## A word of caution

A plugin sends MIDI, including SysEx, to a real instrument. Load plugins only from sources you trust, and check the queue in sandbox mode before saving a plugin you did not write.
