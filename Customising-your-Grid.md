There's a few options here you can utilise.

You can change the overall look of the Grid by changing the theme of the grid in 


     `m.grid.SetFields({`

       `style: "zoom"`

        `posterShape: "16x9"`
    `})`
The style can be `standard`,`hero` or `zoom`. Feel free to try out all options before deciding on which look suits you best.

The poster shapes can be changed to `4x3`,`16x9`,`Square`,`Portrait`.


You can **change the order of media items** by changing the order of media items in the feeds, as outlined in a [separate page](https://github.com/Keepingshtum/CP2/wiki/Using-this-repository---Customising-this-channel#part-one-customising-the-feed)

To **change the order in which categories show up**, you will have to move around some loops.

Head over the CHRoot.brs and notice the following loops:

   ` ' For continue watching`

    `for each fieldInJsonAA in jsonAA`

        `if Instr(1, "movies For You", fieldInJsonAA) <> 0 and BookmarksHelper_GetBookmarkData(m.top.content.id) <> 0`

            `mediaItemsArray = jsonAA[fieldInJsonAA]`

            `itemsNodeArray = []`

            `for each mediaItem in mediaItemsArray`

                `itemNode = ParseMediaItemToNode(mediaItem, fieldInJsonAA)`

                `itemsNodeArray.Push(itemNode)`

            `end for`

            `rowAA = {`

               `title: "Continue Watching"`

               `children: itemsNodeArray`
            `}`

           `resultNodeArray.children.Push(rowAA)`
       `end if`
    `end for`

What you want to do, is cut/paste this entire loop over/under The other loops. So for example, if you want your movies to show up first and your continue watching next, you do:


   ` ' For normal videos`

    `for each fieldInJsonAA in jsonAA`

        `' Assigning fields that apply to both movies and series`

        `if Instr(1, videolist, fieldInJsonAA) <> 0`

            `mediaItemsArray = jsonAA[fieldInJsonAA]`

            `itemsNodeArray = []`

            `for each mediaItem in mediaItemsArray`

                `itemNode = ParseMediaItemToNode(mediaItem, fieldInJsonAA)`

                `'?itemNode`

                `itemsNodeArray.Push(itemNode)`

            `end for`

            `rowAA = {`

               `title: fieldInJsonAA`

               `children: itemsNodeArray`

            `}`

           `resultNodeArray.children.Push(rowAA)`

       `end if`

    `end for`

`   ' For continue watching`

    `for each fieldInJsonAA in jsonAA`

        `if Instr(1, "movies For You", fieldInJsonAA) <> 0 and BookmarksHelper_GetBookmarkData(m.top.content.id) <> 0`

            `mediaItemsArray = jsonAA[fieldInJsonAA]`

            `itemsNodeArray = []`

            `for each mediaItem in mediaItemsArray`

                `itemNode = ParseMediaItemToNode(mediaItem, fieldInJsonAA)`

                `itemsNodeArray.Push(itemNode)`

            `end for`

            `rowAA = {`

               `title: "Continue Watching"`

               `children: itemsNodeArray`

            `}`

           `resultNodeArray.children.Push(rowAA)`

       `end if`

    `end for`

You can apply this logic for all such loops.