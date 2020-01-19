**IMPORTANT:** If the TP:KTANE project is opened in Unity before the dll file was created in the project, it can cause the scripts to break.

Make sure you follow the steps below in order for the reason mentioned above.

To build TP:KTANE you need to:
1. Build the DLL
	1. Open the project TwitchPlaysAssembly project in Visual Studio
	2. Build the DLL using Release mode
    3. Wait until the project is finished building
		1. You may get an error message about a file not being copied. You will create the correct folder in the next step.
		2. If the build fails, you might need to go into the `TwitchPlaysAssembly.csproj` file and change both instances of `<LangVersion>latest</LangVersion>` to `<LangVersion>preview</LangVersion>`.
2. Build the asset bundle
	1. Open the project in Unity
	2. Click "Keep Talking ModKit" and then build the asset bundle
	3. You should be able to launch the game now and test the mod if the asset bundle was built successfully