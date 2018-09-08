## Common Regex

### Basic Sintaxis

Regex expressions are written in between `/  /` , the begining of the text is asigned with a ` ^ ` and the end with a ` $ ` , therefore it should be expresed like this :  `/^  $/` . On the other hand, the escape character is `\` , therefore, to express a dot or a score, one must do it this way: `\.` and `\-`.

A good place to test Regex expressions is [Ragexpal](https://www.regexpal.com/) 

### Name

` /^[^\s][A-Za-z\s]*$/ `

### E-mail

`[A-Za-z\.\-\_0-9]*\@[A-Za-z\.\-\_0-9]*\.[A-Za-z]{1,4} `

### Phone number

`/[0-9]{10}/`