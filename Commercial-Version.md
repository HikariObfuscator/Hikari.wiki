# Commercial Version
## Extra Features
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
- Other features
- And many bug fixes

##  Work In Progress Features in Commercial Version
- C++ RTTI Obfuscation

## But where do I buy it
As much as I'd love to profit a few thousands dollars a year from each user, you probably shouldn't. The open-source version is more than enough to defeat 99% of the script kiddies and hackers out there. The only cases you actually need the private version are:

- I'm too rich and I simply want the best
- My product contains very sensitive algorithms that needs to be well-protected.

Other than that, for usage scenarios like a DRM verification for your software, proper algorithm level implementation plus the open-source version of Hikari is probably a better choice.

## Still want it?
Send me an email after July 2019 so we can discuss further

## Do I get the source-code of it?
Not really, as stated before in this documentation and multiple online resources by third-party, knowing the inner workings of an Obfuscator helps the attacker to defeat the obfuscation easier if he/she has the right skillset. While the open-source components of Hikari has been specifically designed to reduce such impact (which is why I decided to open-source them in the first place), some components simply need to remain as private as possible. As such providing source to those components isn't going to benefit anyone because an attacker could just buy the commericial version and use the source-code to defeat some of the Obfuscations
