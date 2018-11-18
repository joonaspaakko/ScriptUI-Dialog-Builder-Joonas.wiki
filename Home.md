The purpose of this web app is to easily design and generate Adobe ScriptUI dialogs. There are various limitations here and there, but the most important items/features, I would argue, are there and you should be able to make relatively complex dialogs with ease. Speaking of limitations, there are small differences between Adobe applications so the dialog preview may not entirely match what you will see in the application. The dialog preview was made using Illustrator CC dialog as the base, so that will have the least amount of differences. 

It's designed to work in modern browsers, such as Chrome or Firefox and not so much Internet Explorer. Dialog data is saved locally by your browser (local storage). So if you refresh the page or come back later with the same browser, your dialog should still be there, as long as nothing goes wrong in the reconstruction of the dialog. There's always the off chance that an error of some kind wipes it clean. If you’re browsing in incognito mode, your browser will forget this data as soon as you close the tab or window.

> You can find instructions in the wiki sidebar →

## Comparison between ScriptUI Dialog Builder preview (left) and Illustrator CC 2019 (right)

The dialog was made using ScriptUI Dialog Builder and the code it generates was passed through Illustrator CC 2019. You can find the JSX and the importable JSON in this [Gist](https://gist.github.com/joonaspaakko/29c8bc6321fdb76b8fd6daa32745724e).

This is admittedly a very isolated example as it's not displaying all of the items and the structure is not incredibly complex. Not to mention the sometimes small and sometimes big differences between applications.

[(Click to enlarge)](https://github.com/joonaspaakko/ScriptUI-Dialog-Builder-Joonas/blob/master/wiki-images/Comparison.png)
[[[https://github.com/joonaspaakko/ScriptUI-Dialog-Builder-Joonas/blob/master/wiki-images/Comparison.png|alt=Comparison between ScriptUI Dialog Builder and Illustrator CC 2019]]](https://raw.githubusercontent.com/joonaspaakko/ScriptUI-Dialog-Builder-Joonas/master/wiki-images/Comparison.png)