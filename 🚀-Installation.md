1.  **Download:** Download the `ts-loading` resource.
2.  **Placement:** Place the `ts-loading` folder directly into your FiveM server's `resources` directory.
3.  **Server.cfg:** Add `start ts-loading` to your `server.cfg` file. Ensure it's started **before** any resources that might call `ShutdownLoadingScreen()`.
4.  **Dependencies:** Ensure `fxmanifest.lua` is correctly configured (it should be by default) to include all necessary files.