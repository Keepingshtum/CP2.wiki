in components/SGDEX/Views/VideoView/EndcardView/EndcardView.xml, here's the code of relevance:

`        <Rectangle`

            `id="topRectangle"`

            `color="0x000000FF"`

            `width="1280"`

            `height="360"`

            `translation="[0,0]"`
        `/>`
        `<Rectangle`

            `id="bottomRectangle"`

            `color="0x000000FF"`

            `width="1280"`

            `height="360"`

            `translation="[0,360]"`

        `/>`
        `<Poster`

            `id= "BGimage"`

            `width="1280"`

            `height="720"`

            `translation ="[0,0]"`

        `/>`

Essentially, we have 2 rectangles behind a background image which could be blank. If it is, it's just a dark black background with the next up items and a play again button. 

The tags are self explanatory, but take note of the special hexcodes: it's RRGGBBAA, instead of the usual RRGGBB hex codes one might be used to.

in components/SGDEX/Views/VideoView/EndcardView/EndcardView.brs:

`    m.top.posterShape = "16x9"`

All the customisations from the grid also apply here, i.e The poster shapes can be changed to `4x3`,`16x9`,`Square`,`Portrait`.

`    m.BGImage.uri="pkg:/images/endcardbg.jpg"`

This URL can be changed to reflect to a different image in the folder (if you wish to rename your image or use a different format)