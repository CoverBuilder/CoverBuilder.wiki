Coverbuilder comes with an installation file (CoverBuilder.zxp) containing the extensions to be installed by the Adobe Extension Manager. Opening this file will start Adobe Extension Manager guiding you through the installation process.

You can also install the scripts manually:

##Manual Installation

#CoverBuilder

CoverBuilder is a start-up script for InDesign and must therefore reside inside the “startup scripts” folder as shown below:

	Your Application Folder/Scripts/startup scripts/CoverBuilder_INDD_StartUp.jsx

After restart CoverBuilder will appear in the new file menu:

	File » New » Cover…


####Installing your licence file
When you receive your licence [CoverBuilder.licence] you should copy it into the following location:

	~/Library/Application Support/CoverBuilder/

CoverBuilder will automatically read your licence file and remove the ‘UNREGISTERED’ button as promised.

#CoverBuilderPS
Installing CoverBuilderPS is much the same as installing any other preset. First, copy the script into the Presets/Scripts subfolder:

	Your Application Folder/Presets/Scripts/CoverBuilderPS.jsx

Then, after you quit and restart Photoshop, CoverBuilderPS will automatically appear in the scripts sub-menu:

	File » Scripts » CoverBuilder