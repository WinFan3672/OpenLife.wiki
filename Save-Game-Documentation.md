# Introduction
OpenLife contains a working saving and loading system that, unlike popular projects, does not use token serialisation. So, in order to make my garbage code less confusing, I have written up a full explanation of the save game system and its various conversion utilities. 
# OLL [Alpha 10-11]
The original `OLL`system was extremely simple, so it will not have much explanation behind it. It was dropped very quickly for a reason.
## Saving
A string would be created, with 14 variables placed one after the other, separated with a `|`. After this variable is created, it is endoded into UTF-8 and that is encoded into base64. The average OLL save file looks like this:
`Sm9obnxTbWl0aHwyNnwxLjB8MC43MnwxfDF8MC44OXwxfDAuMjUtNjB8SXNvYmVsIFNtaXRofEhh
cnJ5IFNtaXRofDU4fDYz
`

The decoded version of that save file looks like this:
`John|Smith|26|1.0|0.72|1|1|0.89|1|0.25-60|Isobel Smith|Harry Smith|58|63`

As you can see, there are variables separated by a `|`. This data would be saved to a file with an `OLL` file extension.

## Loading
The game would theoretically be able to decode the save file back into plaintext and create a list by splitting the array by every `|`. After that, variables could be assigned by replacing them with an entry on the list before jumping to adult(). This never happened, since there were too few variables for the game to load. As a result, `OLL` was replaced with `OLL2` very quickly.
## Save Conversion
The OOCU [OLL to OLL2 Conversion Utility] is a utility built into Alpha 12.4 that allows the user to convert an OLL into an OLL2. It essentially opens an OLL file, decodes it, converts it into a list and creates a second list object filled with empty data and data from the OLL file. After that, the list is made into a string and encoded into base64. 

The OOCU creates a save file that is permanently locked into Alpha 12-based versions, by stating that the version of OpenLife it accepts is "12.x". Alpha 12.4 and higher can open these files, but Alpha 13+ do not recognise them.

# OLL2
OLL2 is similar to OLL in a lot of ways, but way better. Read the documentation on how saving and loading works, since it is basically the same.
## Improvements over OLL
The first 2 "elements" of the save file are identifiers for the OpenLife version, such as "Alpha" and "12". This means that later releases can identify save files from older releases and either convert them or refuse to load them. As a result, OLL2 files are a lot more flexible, since you can always add more data in the next version without affecting previous versions of the game, since they will be unable to load it.
## Disadvantges of OLL2 compared to OLL
There aren't any. It's incredibly similar and saves a lot more data [with Alpha 14 saving 84 variables, compared to OLL's peak of 14.] and has future-proofing in mind. It is backwards and forwards compatible, since any OLL2 version can identify and process it.