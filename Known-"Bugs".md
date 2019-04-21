Every single bug listed below is directly extracted from [@LeadroyaL](https://github.com/LeadroyaL) 's blog

- Strings are copied on a per-function basis so the following code won't work:
```
#include<stdio.h>
char hello[] = "HelloWorld!\n";
void repeat(){
printf(hello);
}
int main(){
hello[0] = 'A';
printf(hello);
repeat();
return 0;
}
```
This "very stupid bug"(direct quote from his blog) is [documented](https://github.com/HikariObfuscator/Hikari/wiki/StringEncryption) since the very beginning. And the reason is not many people will write code like that, and this kind of implementation helps to prevent cases that one dump of the decrypted string broke the encryption on all global references.
- Flags in ``FunctionCallObfuscate`` uses hard-coded values from host platform and could be wrong in cross-platform environments and could break on non-Apple platforms:   

This is by-design because most users of this project are only targeting Apple platform and it's probably stupid to ask for the value from naive users. In the private version, this valve is calculated on-the-fly depending on target triple.

- Parallel Access to StringEncrypted function results in racing condition:  

Also [documented](https://github.com/HikariObfuscator/Hikari/wiki/StringEncryption) since the very first beginning

- Cross-TU String Reference is handled incorrectly:  

The following two code snippets won't compile due to original string wiped:
```
#include <stdio.h>

extern char c[10];
int main() {
    printf("c=%s\n", c);
}
```
```
#include <stdio.h>
 
char c[10] = {'1', '2', '3', '4', '5'};
```

- StringEncryption inserts junk code even if the function contains no string references

This probably the only actual bug, congratulations! Although it should be apparent that the actual impact of this bug is approximately zero. 
