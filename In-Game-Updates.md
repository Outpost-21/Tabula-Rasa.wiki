Some of you may have already seen many of my mods make use of an update listing on the in-game main menu screen, off to the left in an unintrusive popup that can be dismissed by right clicking or take you to the steam page with a left click. If you also want to have your mods display update info in-game, and even highlight important info with the "emergency orange" look to it, you can also use it! It's all just a very simple def. I'll show an edited one from **Outer Rim - Core** as an example.
```xml
<TabulaRasa.UpdateDef>
        <!-- The defName is what is used to mark an update as read when right clicked, 
             and ideally you don't want every possible previous update to show up in 
             the list, so what I've been doing is just changing the one UpdateDef in 
             each mod so it'll only ever have the latest one. Just make sure the defName
             is changed too, no errors come from removing UpdateDefs so don't worry about
             that. I do this by using the date of the update in it. -->
	<defName>OuterRim_Core_26032023</defName>
        <!-- Speaking of the date, this is how it's organised properly, stick to 
             Year/Month/Day if you want to be consistent, differ from that and you're 
             choosing to confuse people intentionally. I don't care if your country uses 
             a different format, this is how I've set it up. -->
	<date>2023/03/26</date>
        <!-- Banner image is completely optional, the size I found looked best was 500x40
             for a simple name banner. -->
	<banner>UpdateInfo/O21OuterRim</banner>
        <!-- Content is just the raw text in the update message. As of writing it doesn't 
             support anything fancy, but that may change in future. -->
	<content>Additions:
- Blah Blah Blahaj

Left click to go to Workshop page, Right click to dismiss update.</content>
        <!-- This link is what people will be taken to if they left click, currently
             I tend to send them to the workshop page, but if you have a wiki that
             may be more fitting, especially for showing specific new content. -->
	<linkUrl>https://steamcommunity.com/workshop/filedetails/?id=2919227155</linkUrl>
        <!-- The important marker should only be used if you have genuinely important info.
             I've barely used this and the last time was when it was a save breaking update
             on a WIP mod with a link to download the older version as the URL if they had a
             running save they wanted to continue. That sort of important, not "oh I made fairies blue now" -->
	<important>False</important>
</TabulaRasa.UpdateDef>
```

Limitations: Due to the way the info pops up, scrolling the window isn't possible, if you have a lot of information to display, put it somewhere like the change notes on Steam instead and link to them with a short summary of the update in-game instead. This wasn't intentional but I don't want it fixed as I feel these updates should be kept brief, people don't like reading.