# Alpha 1-10
These versions are considered deprecated. They will not get bug fixes and we will not accept any `issues` or `pull requests` related to them.
## Save Files
The save file system used by these old versions [`.oll`] is outdated and cannot be loaded in modern versions. 
### The Problem With `OLL`

The `OLL` file format is a mess. `OLL` [OpenLife Life] was the original system for saving and [potentially] loading lives. It was used from Alpha 10 to Alpha 11. There are several versions of `OLL`, each of which have virtually no consitency between releases, since there is no versioning in OLL. As a result, there are multiple versions of `OLL`, each with basically identical-looking files. `OLL2`has a versioning system that clearly dictates what version it is from, allowing for backwards-compatible conversion, version checking, amongst other things. `OLL`, on the other hand, has no such thing and this makes it a mess to convert `OLL` to `OLL2`.

On top of this, only 14 variables were saved in `OLL`, compared to the nearly 90+ saved by Alpha 14. This results in a lot of empty data. As a result, the OLL file system was incredibly poor and I am glad that I replaced it with a similar but revamped `OLL2` system. `OLL2` has everything `OLL` didn't, including support for multiple versions of OpenLife in a way that does not require a new file format. As a result, `OLL2` is extremely easy to build upon and can easily be updated to newer releases. This issue is very low priority, however, so I will not be fixing it.

### Solutions
Alpha 12.4 contains the OOCU [OLL to OLL2 Conversion Utility], which can convert `OLL` files made in Alpha 11 to Alpha 12 ones. Sadly, `SGCU` [the utility that converts save files into save files for newer releases of OpenLife] does not work with OOCU-converted save files. The output it produces makes the game crash when trying to load. Looking at the error, it cannot convert a string of text into an integer, which suggests that the alignment is wrong. While the utility is great, it is limited because you cannot upgrade the save file, since that would corrupt it permanently.

# Alpha 11
Alpha 11 is being deprecated when Alpha 15 is released. When this happens, it will become a legacy version of OpenLife. This version has aged incredibly poorly in the past month, sicne 3 more releases have appeared since, providing a lot more content. This makes this version feel absolutely geriatric. Bug fixes will no longer be accepted and updates will be highly unlikely to be released, unless it is a security patch.
## Save files
Alpha 11 was the last version to use OLL save files. Alpha 12.4 contains the OOCU [OLL to OLL2 Conversion Utility] which can upgrade save files to Alpha 12. However, the resulting save file cannot be converted to Alpha 13 or higher. That needs to be done manually.
## Deprecation Warning
Alpha 11 will be deprecated when Alpha 15 is released.


# Alpha 12
Alpha 12 is not accepting new features but bug reports are welcome. 
## Save Files
`Alpha 12` save files are supported by Alpha 12 and higher. `Alpha 12` save files will be usable in newer releases for a long while yet, since the `Save Game Conversion Utility` will be able to convert them without issues.
## Deprecation Warning
Before `Alpha 12` gets deprecated, you will be made aware of it and will have time to be able to convert your saves to the latest version, before it is too late.
## SGCU
The `Save Game Conversion Utility`, present in all `OpenLife` versions since `Alpha 11`, can convert `Alpha 12` save files to newer versions. Proper documentation will be provided.


# Alpha 13
Alpha 13 is not accepting new features but bug reports are welcome. 
## Save Files
`Alpha 13` save files are supported by Alpha 13 and higher. `Alpha 13` save files will be usable in newer releases for a long while yet, since the `Save Game Conversion Utility` will be able to convert them without issues.
## Deprecation Warning
Before `Alpha 13` gets deprecated, you will be made aware of it and will have time to be able to convert your saves to the latest version, before it is too late.
## SGCU
The `Save Game Conversion Utility`, present in all `OpenLife` versions since `Alpha 11`, can convert `Alpha 13` save files to newer versions. Proper documentation will be provided.

# Alpha 14
Alpha 14 is the latest build of OpenLife. Bug fixes are accepted.
## Save Files
`Alpha 13` save files are supported by Alpha 14 and higher. `Alpha 14` save files will be usable in newer releases for a long while yet, since the `Save Game Conversion Utility` will be able to convert them without issues.
## Deprecation Warning
Before `Alpha 14` gets deprecated, you will be made aware of it and will have time to be able to convert your saves to the latest version, before it is too late.
## SGCU
The `Save Game Conversion Utility`, present in all `OpenLife` versions since `Alpha 11`, can convert `Alpha 14` save files to newer versions. Proper documentation will be provided.