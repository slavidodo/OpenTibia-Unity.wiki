## Getting started
First of all is clearly installing the latest stable Unity application.

Then clone the other repo to convert your sprites from binary to atlas with PNGs.
https://github.com/slavidodo/opentibiaunity-datspr-converter

Then open the Sprites Converter project and place all your .png files in the folder named "sprites", then select all of them and modify their properties to match your style.. Mostly set the filter to point, and wrap to repeat.

And then Click (in the menu) Assets -> BuildAssetBundle

Then, copy the files that are made in SpritesConverter/Assets/AssetBundles to OpenTibia/Assets/StreamingAssetBundles

Finally, make the extention of the ``appearances.dat`` file ``appearances.txt`` and put it altogether with ``catalog-content.json`` in OpenTibiaUnity/Assets/Resources

Start the client and configure the ip and it will connect to the server.