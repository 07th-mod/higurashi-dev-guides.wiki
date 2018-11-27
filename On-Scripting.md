# Introduction
The goal of this page is to describe the proceedings by which the scripts can be edited to make it flow seamlessly.
After reading everything and experiencing a bit, you should be able to write scripts to play entire scenes properly from scratch.

# Understanding The Script
To start off, glancing at a random part of a script will probably look like occult scrawlings with some bits here and there that make some sense, but will come a time where you will be able to discern and understand every single part.

Because every single line of the script has a meaning, you'll be able to see the superfluous lines that can be removed without affecting(or doing so in a good way) the script. Each additional line takes memory or sequencing time, so trimming down the process usage is important.

A lot of it relies on learning what each part does, by reading documentation, but also by actually seeing the effects directly, so that you become able to associate the methods and the results, to a point where reading the script is enough to visualize it playing out.

Experiencing the effects is an important part to then foresee what the line you're removing or adding will change in the outcome. Especially because there might be some engine-specific changes that might need an adjustment in the scripts from one chapter to the other.

I recommend reading through the script while playing the corresponding scene on the game at the same time, and maybe even try to guess how it goes then see how it actually takes place and maybe understand the little things you had missed.

Here is a scene from Onikakushi to better understand:
`	if (GetGlobalFlag(GADVMode)) { OutputLineAll("", NULL, Line_ContinueAfterTyping); }`
	`OutputLine(NULL, "　今日はレナと魅音に雛見沢をいろいろと案内してもらう日だ。",`
		   `NULL, "Today was the day Rena and Mion were going to show me around Hinamizawa.", Line_Normal);`
	`ClearMessage();`
This here is going to be the most common lines you'll see in the script, I call that a 'text bulk' because it always come as one part.

The first line is the 'header' and will fill the nametag in ADV mode, here it's empty because it's not a spoken line and thus requires an empty name. The last parameter means that it will instantly continue to the next method after being written.

Next is the actual line of text that will be written in the textbox(with the 2 languages), followed at the end by the parameter that determines what happens while writing it. Here it will wait for an input after it has finished writing, then will erase all text from the textbox.

And finally, the last small method line is for the backlog, it will clear everything that's been written since the last cleaning(and the current written text if any), and add it to the log so that you are able to read back if you went too fast or else.

This is the most basic version of 'text bulks' but you'll get to see many variations.
`	DisableWindow();`
	`PlayBGM( 1, "msys01", 128, 0 );`
	`ModDrawCharacter(1, 3, "sprite/normal/me2_def_a1_", "0", -160, 0, 0, FALSE, 0, 0, 0, 0, 0, 0, 0, 0, 0, FALSE );`
	`ModDrawCharacter(3, 2, "sprite/normal/re2a_def_a1_", "0", 160, 0, 0, FALSE, 0, 0, 0, 0, 0, 0, 0, 20, 0, FALSE );`
	`DrawSceneWithMask("background/ie1", "left", 0, 0, 1300 );`
Now, the script is going to do a transition scene. First off, as for most of the effects outside of sounds and musics, to avoid dividing the attention, you will want to remove the now 'useless' textbox with DisableWindow();(which is being drawn back whenever you write text, so it's only temporary).

Then, a music will start being played, and you'll see some magic at work while the new background is drawn from left to right with both character sprites. 

Normally, you'd think the sprites to be drawn first, but because of the last parameter being put to FALSE, the sprites 'pass priority' and have the last method keeping priority having everything happen at the same time, and that's how the character sprites are not being erased by the DrawScene happening afterwards.

There is a number of other parameters but I'll extend on those later on.
`	if (GetGlobalFlag(GADVMode)) { OutputLineAll("", NULL, Line_ContinueAfterTyping); }`
	`OutputLine(NULL, "　待ち合わせ場所ではすでにレナと魅音が待っていた。",`
		   `NULL, "Rena and Mion were already waiting at the meeting place.", Line_Normal);`
	`ClearMessage();`
	`DisableWindow();`
	`ModDrawCharacter(1, 3, "sprite/normal/me2_tokui_a1_", "1", -160, 0, 0, FALSE, 0, 0, 0, 0, 0, 0, 0, 0, 200, TRUE );`
Another simple line followed by a facial expression change, done by drawing the character sprite on top of itself; by keeping most of the parameters the same, it will looks as if only the face changes. 

Note that this time, the priority is kept so that the character is fully drawn before continuing.
`	if (GetGlobalFlag(GADVMode)) { OutputLine("<color=#5ec69a>魅音</color>", NULL, "<color=#5ec69a>Mion</color>", NULL, Line_ContinueAfterTyping); }`
	`ModPlayVoiceLS(3, 3, "ps3/s19/03/990300077", 256, TRUE);`
	`OutputLine(NULL, "「圭ちゃん、遅いぞー！」",`
		   `NULL, "\"Kei-chan, you're late!\"", GetGlobalFlag(GLinemodeSp));`
`	if (GetGlobalFlag(GADVMode)) { ClearMessage(); } else { OutputLineAll(NULL, "\n", Line_ContinueAfterTyping); }`
Ending with a spoken sentence, this time, the 'header' line will write the name(with a color tag proper to Mion), then start playing the voice file before writing the sentence. 

That way, you will have the text and voice playing at the same time(because ModPlayVoiceLS doesn't hold priority).

And for the last bit, it will act the same if you are in ADV mode, but in NVL mode, it won't clean the text and only skip a line, creating a wall of text because there is more space than the little textbox of ADV mode.

Now that I explained most of it, this is what it looks like in action:

https://www.youtube.com/watch?v=gDOm4B5PYoY

As you will perhaps have noticed, there was already a bgm playing and a scene drawn. And that is because you need to always remember there is a continuity in the scripts that means you need to always remember or be aware of it.
# Sequencing Properly

# What To Watch Out For

# Commonly Used Tools

# Chapter Engines Differences