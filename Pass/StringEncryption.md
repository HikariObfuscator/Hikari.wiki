Pass ``-mllvm -enable-strcry`` to enable. **Unlike Armariris** , we provide support for ObjC-Style strings and better over-all security.
## Implementations

- We "unfold" ConstantExpressions into Instructions for all functions.
- We collect all strings used in this function and "copy" them, modify all uses to our copy
- We also create a new GV marking status of if the copies have been decrypted.
- We insert detection as well as decryption code at function start.Note this is done atomically so it should be thread-safe(Hopefully).
- We write flag back to mark the GVs have been decrypted(Also atomically).
- We clean-up uses and erase the original GV if it's no longer used

## Note
- ~~Atomic Status Loading/Saving is guaranteed through explicitly mark corresponding ``LoadInst``/``StoreInst`` with ``Acquire``/``Release`` flag. While this shouldn't be an issue on most targets and their corresponding LLVM Backends, it's completely possible that some obscure backend/target doesn't support hardware level locking and thus introduce racing condition. In that case you might need to add your own locking/unlocking code. Again, this is not gonna happen on major targets I'm aware of.~~
- StringEncryption Protected Function's first entry is **NOT THREAD SAFE!**
