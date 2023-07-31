Some of you may have already seen many of my mods make use of an update listing on the in-game main menu screen, off to the left in an unintrusive popup. If you also want to have your mods display update info in-game, and even highlight important info with the "emergency orange" look to it, you can also use it! It's all just a very simple def. I'll show an edited one from **Outer Rim - Core** as an example.
```xml
<TabulaRasa.UpdateDef>
        <!-- The defName is what is used to mark an update as read when right clicked, 
             and ideally you don't want every possible previous update to show up in 
             the list, so what I've been doing is just changing the one UpdateDef in 
             each mod so it'll only ever have the latest one. Just make sure the defName
             is changed too, no errors come from removing UpdateDefs so don't worry about
             that. I do this by using the date of the update in it behind the mod name, 
             should be pretty much impossible to overlap this way. -->
	<defName>OuterRim_Core_26032023</defName>
        <!-- Speaking of the date, this is how it's organised properly, stick to 
             Year/Month/Day if you want to be consistent for everyone. -->
	<date>2023/03/26</date>
        <!-- Banner image is completely optional, the size I found looked best was 500x40
             for a simple name banner. -->
	<banner>UpdateInfo/O21OuterRim</banner>
        <!-- Content is done as a list, so you can have multiple headers with sections of 
               text following and even an image per section too, they're rendered as header, 
               then text, then image regardless so if you want to do it in a different 
               order you would need to do separate list items with each part. -->
	<contentList>
	     <li>
	          <header>Additions:</header>
	          <text>Blah blah blah whatever text you want here</text>
	          <image>Path/To/Image/Like/Any/Other/Texture</image>
	     </li>
	</contentList>
        <!-- This list of links will appear as icons with the labels as tooltips in the top 
               right of your update content window. Very straightforward, just opens the browser. -->
        <links>
	     <li>
	          <linkLabel>Steam Workshop</linkLabel>
	          <linkUrl>https://steamcommunity.com/workshop/filedetails/?id=2919227155</linkUrl>
	          <linkTex>TabulaRasa/UI/Steam</linkTex> 
                  <!-- Tabula Rasa has included icons at this path, for 'Steam' and 'GitHub', 
                  if you don't list a texture it'll use a default hyperlink icon. -->
	     </li>
	</links>
</TabulaRasa.UpdateDef>
```

Don't worry about how much is in an update, if it overflows the box provided, it'll add a scrollbar.