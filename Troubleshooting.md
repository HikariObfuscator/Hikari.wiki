# ld: file not found: /Library/Developer/Toolchains/Hikari.xctoolchain/***
This is due to Xcode's Default Toolchain, located at ``/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/`` contains stuff not packed into Hikari.Just copy corresponding directories over.I intentionally didn't copy those over for releases due to copyright reasons. You could also run ``rsync -ua /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/ ~/Library/Developer/Toolchains/Hikari.xctoolchain/ `` to achieve this

# mismatched subprogram between llvm.dbg.declare variable and !dbg attachment
On Release Builds of LLVM this should be a warning and won't crash compiling. Do note, however, that all debugging information are messed up so you probably won't be able to debug your program using Hikari.
To silence this warning/error, turn off generating debug information. If you are invoking clang from command-line, this should be the default behavior. ~~Currently there is no plan to fix this issue~~ Fixed in ``a88945``
