# What Can Be Customised

Currently, buttons can be customised to read whatever they want. 

Have a look in components/DetailsView.brs:

 `` if details.content.TITLE = "Music"``

            ``buttonsToCreate.Push({ title: "Play Track", id: "continueaudio" })``

            ``buttonsToCreate.Push({ title: "More like this", id: "More" })``

            ``btnsContent = CreateObject("roSGNode", "ContentNode")``

            ``btnsContent.Update({ children: buttonsToCreate })``

            ``details.buttons = btnsContent``

Above is an example of how buttons are created and pushed to the view. 'title' is used for the button label, and id is analogous to the HTML id- we use it to refer to the button inside the code.

Button Order is also easily switched around. just shift the order in which buttons are pushed.

Button padding and the whole buttonbar is, however, more complex.

You want to head over to components/SGDEX/Views/DetailsView/DetailsView.xml for this one.


 `
<Group>`

                `<LabelList`

                    `id="buttons"`

                    `numRows="4"`

                    `itemSpacing="[0,10]"`

                    `itemSize="[593, 48]"`

                `/>`

                `<LayoutGroup`

                    `itemSpacings="[40]"`

                    `translation="[0, 258]">`

                    `<Label`
                        `id="description"`

                        `wrap="true"`

                        `maxLines="5"`

                        `width="593"`
                    `/>`

                    `<Label`
                        `id="actors"`

                        `wrap="false"`

                        `width="520"`
                    `/>`
                `</LayoutGroup>`
            `</Group>`

This is the group you want to edit. `numrows` dictates the number of rows visible on the details screen without having to scroll.

`itemspacing` is analogous to css padding- how far apart the buttons are. Item size dictates the whole area of the buttonbar.

The second layout group is in charge of showing actors, if any are populated in the feed, as well as the title description.
