Super-B Epsilon Recovery (The v1.3.5 "Brick" Fix) I have developed a script to update and restore Epsilon batteries bricked following the v1.2.5 firmware update.

You have two options:

* Download a legacy version of the Super-B app from a site like APKPure. The app contains the older firmware. Use the app to "downgrade" your firmware and restore functionality.

* Extract the firmware from the app yourself and use this script to push it to your battery.

The Problem: Disassembly shows that key voltage thresholds were changed in fw.1.3.5. Logs indicate the new application reads the Non-Volatile Memory (NVM) and encounters either legacy threshold data or corrupted noise. This causes the battery to remain stuck in bootloader mode, failing to exit to the application loop.

From my analysis, the vector table in fw.1.3.5 was changed. Because it is committing to NVM in a protected state (i.e., bootloader mode), either the logs are corrupted or the firmware is attempting to read the wrong sector for application loop initialization. 

The Reality: 100% of the "bricked" batteries I’ve restored are hardware-healthy.

The Theoretical (Untested) Solution: The process involves a UART memory dump and EEPROM removal to identify and overwrite corrupted logs. Then, the state s ILLBEBACK command is used to force the NVM back into writable mode for a flash overwrite. This in theory should be persistent, but what good is a persistent state, if the new state offers no new functionality that isnt otherwise settable. AFAIK, only the node set function is an as of yet unconfigured element in previous firmwares. (working on that)

Note on Safety: This restoration returns the battery to its originally released firmware. Because this original firmware is what earned the battery its Marine Certification and TÜV approval, it remains a perfectly safe and validated state—regardless of the issues introduced in later updates.