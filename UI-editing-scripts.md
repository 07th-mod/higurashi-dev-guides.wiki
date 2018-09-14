Written by [@tellowkrinkle](https://github.com/tellowkrinkle/).

These [scripts](https://github.com/07th-mod/ui-editing-scripts/tree/master/scripts) can be used to easily update the `sharedassets0.assets` file in Higurashi games. This can save a lot of clicking in UABE and string edits were not even possible without these scripts.

Note: All scripts require Python 3, you may need to replace calls to `pip` and `python` with `pip3` and `python3` if that's what they are on your computer.

There is also another [tool](https://github.com/07th-mod/ui-editing-scripts/blob/master/README.md) written in Rust which can simplify the process even more and you might not even need to read all the details below.

# Installation

Before using these scripts, run the following command to install the dependencies. If you run into an issue with `decrunch` then read bellow.

```
pip install numpy Pillow unitypack
```

UnityPack has dependency on something called `decrunch` which requires Visual C++ Build Tools 14.0 (on Windows) but can still fail to install even if you have them. We're not using the part that needs `decrunch` (it's only used to decompress certain formats of image assets) anyway so if you run into these issues, simply download [this fork](https://github.com/tellowkrinkle/unitypack) of unitypack where the dependency is removed and install if with `python setup.py install` from within its folder.

# UnityTextModifier
This script will allow you to edit text files embedded in the asset files of games. This includes most UI elements.

UnityTextModifier.py requires three arguments, the `.assets` file that contains the text you want to edit, a JSON file listing the edits you want to make, and an output directory where the edits will be outputted.  The JSON file should be formatted as an array of objects with the fields `CurrentEnglish`, `CurrentJapanese`, `NewEnglish`, and `NewJapanese`.  There's also an optional `Discriminator` field, which shouldn't be used unless the script finds multiple copies of your string in the file, in which case it should tell you what values can be put there.  Here's an example JSON file:
```json
[
	{
		"CurrentEnglish": "Original",
		"CurrentJapanese": "オリジナル",
		"NewEnglish": "PS3",
		"NewJapanese": "PS3"
	}, {
		"CurrentEnglish": "Updated",
		"CurrentJapanese": "新規",
		"NewEnglish": "MangaGamer",
		"NewJapanese": "MangaGamer"
	}, {
		"CurrentEnglish": "Watanagashi 12-3",
		"CurrentJapanese": "綿流し編　１２日目３",
		"NewEnglish": "Watanagashi Day 12-3",
		"NewJapanese": "綿流し編　１２日目３"
	}
]
```
Run the program with `python UnityTextModifier.py sharedassets0.assets changes.json outputFolder`
The program will then output one ###.dat file per change into the specified output folder, where the ### is the object ID of the file that it should replace in the assets bundle.  These can be used directly with `EMIPGenerator.py` or manually added in using UABE.

# EMIPGenerator
This script will allow you to collect large numbers of asset bundle modifications into one large file that can be applied in one step using UABE.

EMIPGenerator requires three arguments, the `.assets` file that you want to edit, a directory of edits to make, and the name of the output file (should have the extension `.emip` or UABE won't let you load it).

The edit directory will be read as follows:
* Files that start with a number will replace the object with that number in the assets folder.  For example, `2345.dat` will replace object number 2345.  `2345 Some helpful note as to what this file is.dat` will also replace object number 2345.  Files outputted by UnityTextModifier will be named properly to get picked up by this mode.
* Files that don't start with a number but are in the format `name_type.dat` will replace the first item in the bundle that has that name and type (for example, `ConfigHigurashi_Texture2D.dat` will replace the first item named `ConfigHigurashi` that is a `Texture2D`.  Note that due to issues with UnityPack misreading files, the application uses a very messy way of searching files and therefore may not properly work with all file types in this mode.  The first time you try to add a file in this mode, make sure the program doesn't print `Couldn't find object named <name> for <filename>, skipping`, which indicates that the script failed to find an object to replace.  If this happens, manually look up the ID and prepend it to the file.
* Files that end in `.png` will be converted to `Texture2D` assets before they are inserted into the EMIP.
* Any file that does not start with a number or have an underscore in its name will be completely ignored
* Any file that does have an underscore in its name but doesn't match a file in the asset bundle will still be ignored but may cause the program to run slower (due to searching the whole bundle for a matching file)

Run the program with `python EMIPGenerator.py sharedassets0.assets inputFolder output.emip`.  Then, launch UABE and select `File → Load Package File` and select your emip file.  If you get the error `Unable to read the bundle file! (Invalid file or unknown version?)`, this means that you accidentally selected `File → Open` instead of `File → Load Package File`.  Check the box next to the asset file on the following screen and if it doesn't show the full path to the file (starting with `C:` or whatever drive letter it's in), click the button near the bottom to select a base folder that will get the correct path.  Then click `OK`, which will load the main bundle editing interface with all the edits already in.  From here you can immediately select `File → Save` and save the output asset bundle.

### UABE Screenshots
Select `File → Load Package File` and select your `.emip` file
![Load Package File](images/LoadPackageFile.png)
Check the box and add a base folder if needed, then press OK
![Select a base folder](images/LoadPackageStep2.png)
Save the new bundle
![Save the new bundle](images/SaveOutputBundle.png)

# TMPAssetConverter
This script converts assets outputted by the current version of TextMesh Pro into ones that can be read by the version used by the games.  Note that if TextMesh Pro updates it may stop working.  

To use this, you will first need to generate a text atlas using TextMesh Pro.  Newer versions of Unity will output assets in a different format, so you will need an older one.  `5.5.5` is known to work, while `2018.2` is known to not work.  Due the python library having issues reading the assets outputted by TextMesh Pro, you will need to then use UABE to extract the Atlas (Texture2D) and MonoBehaviour files from the asset, using the `Export Raw` button.  If your version of Unity was too new, you'll find out here as UABE will fail to open the asset file.

You'll also need the MonoBehaviour file that you're trying to replace extracted from the game's asset bundle. The MonoBehaviour files contain pointers to other files in the assets so you can't reuse a file extracted from one chapter. For example if you want to replace the `msgothic_0` font, use `Export Raw` on the `msgothic_0 SDF` file and save it as `oldMonoBehaviour.dat`:

![mono](https://user-images.githubusercontent.com/539462/45201903-59aa8580-b277-11e8-969b-414e1376f570.png)

Then, run `python TMPAssetConverter.py newAtlas.dat newMonoBehaviour.dat oldMonoBehaviour.dat outputFolder` and the converter will create two files in the output folder with the same name as the two input files.  These can be substituted back into the asset bundle.  The atlas file can be left out if you don't need to convert it (if you already have a converted copy)

Warning: If your asset is missing the newline character (0x0A), Onikakushi will not render any text.  Other games do not seem to have this issue.

# Getting character lists for font files
To make sure that the character sets you use have all the characters used by the games, use scripts in the [CharacterInfoExtraction](https://github.com/07th-mod/ui-editing-scripts/tree/master/scripts/CharacterInfoExtraction) subfolder.

More detailed info on each of the scripts will be below, but assuming you compiled all the swift programs there and put them in the working directory, you can get a list of all the characters used in the Japanese script like this: `cat pathToHigurashiDataFolder/StreamingAssets/Update/*.txt | ./HigurashiTextExtractor - j | ./UniqueCharacters - > japaneseScriptCharsUsed.txt`.  Note that you can get all the games at once by using multiple wildcards, for example if you have all the Mac versions in a folder you can do all of them at once with `folder/Higurashi*.app/Contents/Resources/Data/StreamingAssets/Update/*.txt`.  Replace the `j` with `e` to get all the characters used in the English script.
That's all you really need for the Japanese script (I recommend taking the kanji from that file and pasting them over the `msgothic_0_charset_Japanese.txt` in the scripts repo to make your final charset)

For English, you'll need to collect a few more files, since the font behind `msgothic_2` will be used to display the game's menus, including the Japanese ones.  Collect all the text used in strings in asset files using `./AssetBundleStringExtractor pathToHigurashiDataFolder/*.assets | ./UniqueCharacters - > assetBundleCharsUsed.txt`.  Then, clone [the DLL code repository](https://github.com/07th-mod/higurashi-assembly) and cat all the `Assets.Scripts.UI.Tips/TipsData.cs` files along with [the console arcs tips JSON](https://github.com/07th-mod/higurashi-console-arcs/blob/master/tips.json) together and run that through `./UniqueCharacters`.  Finally, you can `cat englishScriptCharsUsed.txt assetBundleCharsUsed.txt tipsCharsUsed.txt | ./UniqueCharacters - > englishCharset.txt`.  Like with the Japanese, copy the kanji out of that and paste it over the kanji in the scripts repo's `msgothic_2_charset_OtherLang.txt`.  This is to preserve the extra characters which were added to make translation into other languages easier.