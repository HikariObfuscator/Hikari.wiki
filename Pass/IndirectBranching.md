Pass ``-mllvm -enable-indibran`` to enable.  
Branching Instructions are replaced with indirect branching, which is coverted into register-based indirect calls on supported backend.
This makes disassemblers fail to predict the complete control flow from static analysis  
