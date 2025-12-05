✅ Folders You SHOULD Delete (Safe)

Delete these inside your project folder before opening it with UE 4.27:

✔ Binaries/

Contains compiled binaries from 4.24 → useless for 4.27.

✔ Intermediate/

Contains cached build results → must be rebuilt by 4.27.

✔ Saved/

Optional but recommended.
It can keep some old serialized data that may conflict.

✔ DerivedDataCache/ (if exists)

Safe to delete.

⚠️ Folders You MUST KEEP

Do NOT delete:

❌ Content/

Your assets, maps, materials.

❌ Config/

All your project settings.

❌ Source/

Your C++ code.

❌ Plugins/

(Unless you have any plugins compiled only for 4.24 — those should be recompiled.)

❌ .uproject

Core project file.

🟡 Plugins Folder (Special Warning)

Inside Plugins/:

If you have custom plugins, keep them (4.27 will recompile them).

If you have binary-only plugins (no source) → they will break.

Delete only those without Source folder inside.

If you want, send me a screenshot of your Plugins folder and I will tell you exactly which ones to delete.

🔄 After Deleting the Correct Folders

Do this:

Run GenerateProjectFiles.bat

Build UE4Editor (4.27)

Open the project in 4.27

Let UE auto-convert assets

This is the cleanest migration path.

If you want, I can also review the list of plugins you can safely disable in 4.27 (like WebBrowser, OnlineSubsystemXYZ, SteamCore, etc.) which may crash HTML5 builds.