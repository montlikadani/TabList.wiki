## Information
Fonts component have been added in tablist v5.5.0 in order to use custom fonts that can be found in your client jar file. Also, this is only works in **1.16+** versions.

## How do I add custom fonts into client?
~~The first thing is that custom fonts are **NOT resource packs**, because if they were, it can overwrite the entire client by font. But you can do this by inserting your custom font into an existing downloaded client jar file with just a few clicks and without any heavy type of coding.~~

There is another option, if you put it as a resource pack, but the font file name will **NOT** be `default.json`, but `anotherName.json`, so as not to change the font of the entire client. So just download a resource pack with their font and change the `default.json` to any name. Try with [this](https://download1589.mediafire.com/3p9t1uu9cpvg/rzmkwa34xa0i30l/lobsterfont.zip), just download it and insert into `resource-packs` folder.

As far as I know the `font` component was added in 1.16 as tellraw JSON. For now, it doesn't seem like it can be added to older versions. I haven't tested it, but it will be added later if possible. Take a look [here](https://minecraft.gamepedia.com/Raw_JSON_text_format#History)

Use this little tutorial to help you understand how this `.ttf` file type works as a format:<br>
https://www.reddit.com/r/Minecraft/comments/8yjroi/how_to_add_a_ttf_font_to_your_resource_pack/

You can get a Google Fonts page to help you choose the font that's right for you:<br>
https://fonts.google.com/

## Implementing into client jar
1. Once you have selected your favorite font, download and unzip the `.ttf` file somewhere where you can access it. Next, create a json file whose name can be the name of the downloaded font or something other but **without special characters**. Put `.json` as the file type.

Now we have this two file<br>
![Files](https://i.imgur.com/bsz1EoG.png)

2. Now open your .json file and paste this into the file
```json
{
    "providers": [
        {
            "type": "ttf",
            "file": "minecraft:yourFontName.ttf",
			"shift": [0, 0.5],
			"size": 11.0,
			"oversample": 4.0,
			"skip": ""
        }
	]
}
```
Replace `yourFontName` into the font name you choosed.

3. Save and close the file.
4. Now open the `.minecraft` folder located in your user folder. Open and browse to the `versions` folder, which contains the downloaded versions. Open the `1.16` file where you will find a jar file. Try opening the jar file using _WinRar_, it will take a while to load the files. If successful, open the `assets` folder, including `minecraft`, and finally the `font` folder. Copy the two json and font files and paste the copied items into this folder. Close and start the client.

![Copied files](https://i.imgur.com/tsgSIL9.png)

5. Now go into the tablist.yml file configuration and add the `{font=myFontName}` component to the header/footer list. Replace `myFontName` to the font you selected. Reload the plugin and see what happens.

```yml
header:
- "{font=myFontName}&aThis is a custom font.{/font}"
```
**Don't forget to close the font tag to do not affect other lines.**

Now it looks like<br>
![Example](https://i.imgur.com/tv4QRei.png)