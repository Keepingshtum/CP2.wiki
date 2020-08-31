There's a few things that can be tweaked. 

# 1: The Logo

This one's the obvious option: you want to modify logo.png.

This will be used for the Overhang logo that shows on the top left in the channel home.

Head over to

`components/SGDEX/Views/SGDEXComponent/SGDEXComponent.xml`

`<Overhang id="overhang"  showOptions="true" optionsAvailable= "true" showClock="false" logoUri="pkg:/images/logo.png" translation="[-20,10]"  />`

showOptions shows the "Search and Options" prompt- you can disable it if you wish.

optionsAvailable is a cosmetic field, used to show visual feedback that the options are indeed available.

showClock is used to show users the current time- taken from Roku system time.

logoUri is exactly what you expect- a location which tells Roku where to get the logo from.