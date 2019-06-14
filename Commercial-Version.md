# Extra Features
- GlobalVariable Reference Obfuscation
- Target Jump Address in IndirectBranch Obfuscation
- Anti Disassembler on Certain Archs
- Constant Encryption
- Code Integrity Protection(aka Anti InlineHook,Anti Patching)(Currently supports iOS/macOS only)
- Swift 4.1 Support
- Support all terminators in Flattening, open-source version simply skips the whole function if it contains unsupported instruction
- Virtualization
- Syscall Lowering
- Function Splitting
- Anti Runtime Hook
- Since Aug 2018 I’ve had measures in place in case someday there is a script to deobfuscate the naive open-source implementation of IndirectBranching because I’m fully aware it’s going to be easy. With IDA 7.3 released, that day is today. Commercial version has hardened implementation to prevent such analysis.
- Other features
- And many bug fixes

# Work In Progress Features in Commercial Version
- C++ RTTI Obfuscation

# But where do I buy it
As much as I'd love to profit a few thousand dollars a year from each user, you probably shouldn't. The open-source version is more than enough to defeat 99% of the script kiddies and hackers out there. The only cases you actually need the private version are:

- I'm too rich and I simply want the best
- My product contains very sensitive algorithms that need to be well-protected.

Other than that, for usage scenarios like a DRM verification for your software, proper algorithm level implementation plus the open-source version of Hikari is probably a better choice.

# Still want it?
Send me an email after July 2019 so we can discuss further

# Do I get the source-code of it?
Not really, as stated before in this documentation and multiple online resources by third-party, knowing the inner workings of an Obfuscator helps the attacker to defeat the obfuscation easier if he/she has the right skill set. While the open-source components of Hikari have been specifically designed to reduce such impact (which is why I decided to open-source them in the first place), some components simply need to remain as private as possible. As such providing source to those components isn't going to benefit anyone because an attacker could just buy the commercial version and use the source-code to defeat some of the Obfuscations

# License Model
The private/commercial version has two license models:
- Per-usage payment: A one-time fee is paid upfront. The customer is required to send the project's LLVM Internal Representation (Obtainable by adding ``-S -emit-llvm`` to CFLAGS/CXXFLAGS or enabling full Bitcode in compile options). The customer gets obfuscated binary as well as steps required to make sure that the obfuscated program works without crashes and misbehaviours.
- Annual payment: A one-time fee is paid upfront. The customer gets the full toolkit ported to a form specified (OpenSource Swift/LLVM/Android NDK or injected into Apple Clang) including any updates in the following 365days as well as technical support. Annual customers also have the chance to require for a fully customized obfuscation pass that suits their needs provided the pass is not overcomplicated, otherwise extra fees may apply.

# License
## Distribution Format and redistribution
The toolkit will be distributed in one or more layers of packed/obfuscated binary form which may or may not include a hardware dongle (Subject to discussion with the customer on a case-by-case analysis). The customer is not allowed to redistribute any component of the toolkit outside of its business entity without written consent.
