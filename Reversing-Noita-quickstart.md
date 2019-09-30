# General info
Noita is currently a **32-bit** ~20MB single PE file. SDL2 and Lua5.1 are dynamically linked. Investigation for what all is statically linked into the binary for creating FLIRT signatures is ongoing, currently we know: `C++ stdlib (from VS2013 / MSVC 12.0)`, xxxxx

### RTTI
Noita has extensive RTTI information! Grab [classinformer for IDA](https://github.com/ecx86/classinformer-ida7) from their releases page, extract it to your plugins folder. Not providing a dump of the RTTI classes at this time - we'll release versioned dumps if the developers obfuscate/strip this information.

#### Interesting classes
* `WizardPakFileDevice` - Guess what `wak` in `data.wak` stands for? `Wizard pAK`! 