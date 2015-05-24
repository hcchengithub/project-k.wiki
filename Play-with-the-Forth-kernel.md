> Written with [StackEdit](https://stackedit.io/).

Play with the Forth kernel
==================
Play with the Forth kernel jeforth.js without any preparation, just the only file and your hands.

File
------

jeforth.js (This project has only one file)

You can run node.js then you can play with jeforth.js
--------------------------------------------------

This is fun. You don't need to be very familiar with JavaScript. Go through the following steps then you will know what it is all about.

###1). Run node.js
Node.js is a target application of jeforth.js. You should have installed node.js and setup correctly so just run it:

    node.exe
    
jeforth.js is targeting all JavaScript hosts. i.e. Windows HTA is also a very good application too. Here and now we focus on Node.js.

###2). Include jeforth.js
Do the following two lines to create a jeforth **VM**.

    jeForth = require("./jeforth.js").jeForth;
    vm = new jeForth();

![enter image description here](https://lh3.googleusercontent.com/qY5F3tQ_FGkrJhx4ntDpOBvp-UAn5pblzus6M21bXkY-=w507-h207-p-no)

The first line gets the constructor jeForth. As you can see on the above picture, it's a function. The 2nd line creates an instance named vm (virtual machine). You better choose a permanent name for your project. We can see that vm has only very few methods (init, execute, dictate, stack, and rstack) and properties (words and dictionary) so it's really very easy to handle.

###3). Try the Forth basic feature
jeforth VM knows only two words 'code', 'end-code' and numbers at the beginning. Let's try that,

    vm.dictate("123")
    vm.stack()

![enter image description here](https://lh3.googleusercontent.com/yGkUnIDuOp5pU8P4CnX7eToadvgoxlLDcEF6VfrF6Osg=w517-h207-p-no)

vm.stack() gets you the Forth VM data stack which was empty at first. dictate() method is the way jeforth VM receives your commands (a string). It actually is also the way we feed it an entire Forth source code file (also as a string).

###4). jeforth VM does not know how to 'type'
Define **type()** for your application. For node.js it can be console.log() so let it be:

    vm.type = console.log;
Test 

    vm.type('abc')

![enter image description here](https://lh3.googleusercontent.com/-Ym_2CV-k59cTGSdLmK5XUBThBznGBPHwprUMvD6hLDY=w424-h169-p-no)

###6). vm.init() that teaches the virtual machine how to type a string

    vm.init(vm.type)
    vm.dictate("code hi type('Hello World!!') end-code")
	vm.dictate("hi")

![enter image description here](https://lh3.googleusercontent.com/-3wb1-PheCiw/VWFgUph2sJI/AAAAAAAAe_4/XbswljvESDo/w426-h237/4.JPG)

Did you know what have we done? We defined a new code word! Where type() is recently the only function we need to *teach* jeforth VM. There are a few more butilt-in functions in the VM you can use in Forth word definitions, see below **Built-in functions** and **Global variables** table for all of them. 

###7). Define the 'words' command 

    vm.dictate("code words for(var i=1; i<words.root.length; i++) type(words.root[i].name) end-code")
    
    vm.dictate("words")

![enter image description here](https://lh4.googleusercontent.com/-BatpXiV-bEg/VWGIeCJp8II/AAAAAAAAfAk/m9Ina5tzQ7Y/w809-h175-no/5.JPG)

'words' is a basic Forth word (or a Forth command) that lists all words of the recent active vocabularies. This example shows you how to define it. We have only 4 words so far as shown on the above picture. The only vocabulary is 'root' now. 

###8). Define the '+' , '.s' , and 's"' commands 
 
    vm.dictate("code + push(pop(1)+pop()) end-code")

    vm.dictate("code .s for(var i=0; i<stack.length; i++) type(i + ': ' + stack[i]) end-code")  

    vm.dictate('code s" push(nexttoken(\'"\'));nexttoken() end-code')
    
    vm.dictate('s" Forth" s"  is the easist" s"  programming langage" .s + + .s')


![enter image description here](https://lh5.googleusercontent.com/-LkJU0VXTxHg/VWGaB8EWKPI/AAAAAAAAfA4/Xhm6T1LZPtY/w662-h83-no/6.JPG)

This example demonstrates how to use built-in functions push(), pop(), nexttoken() and the 'stack' global variable which is the center of a Forth system. Below tables list and explain all of them. Did you find the last line of the above example actually uses new words ( s" .s and + ) that are just defined in prior? 

Let me know (hcchen5600@gmail.com) if you can't understand anyone of the above  examples. Let's see how to improve them although I'd like to keep this document as short as possible. 

Global variables and Built-in functions
===============================


Global variables and built-in functions can be seen, and you are welcome to use them, in code word and colon word definitions.  They are not visible outside the jeforth VM. The below tables are necessary to this document but you are encouraged to read the jeforth.js source code directly. It's short, interesting and with a lot of comments.

Global variables
-------------------

| No.   | Global variable initial definition| Description |
--------|----------|---------
| 1  | var vm = this; | Refer to the Forth VM self. |
| 2  | var wordhash = {}; | Forth words of recent active vocabularies. Find and get the word object through its name at the highest speed. |
| 3  | var RET=null;| The 'ret' instruction code. It marks the **end** of a colon word. |
| 4  | var EXIT="";| The 'exit' instruction code. Same effect as 'ret' but used **in** colon definitions (instead of at the **end** of them). |
| 5  | var stop = false;| The flag to stop the outer loop. |
| 6 | var newname = "";| The last new word's name. |
| 7 | var newxt = function(){};| The last new word's executable. |

Above variables may not be seen in a traditional Forth system and that's all. Following ones are common Forth global variables you probably are very familiar with them already .

| No.   | Global variable initial definition| Description |
--------|----------|---------
| 8 | var compiling=false; | The conventional flag of the Forth system state which is either compiling or interpreting. |
|  9 | var ip=0; | The instruction pointer. Always points to the next word when in the inner loop. |
| 10 | var stack = []; | The data stack. |
| 11 | var rstack = []; | The return stack. |
| 12 | var vocs = []; | The vocabulary list. e.g. ['root','forth','assembler', ...]|
| 13 | var words = []; | The master word-list. e.g. words['root'][], words['forth'][], words['assembler'][], ... etc. |
| 14 | var current = "root"; | The recent definition of word-list or vocabulary. |
| 15 | var context = "root"; | The recent top priority word-list or vocabulary.|
| 16 | var order = [context]; | Active vocabularies and their priority order. |
| 17 | var dictionary=[]; dictionary[0]=0; | The Forth VM memory. |
| 18 | var here=1; | Index of the Form VM memory. Next free address. |
| 19 | var tib=""; | The conventional Forth system's Terminal Input Buffer string. |
| 20 | var ntib=0; | The index of TIB string. |

Built-in functions
---------------------

| No.   | Built-in function | Description |
--------|----------|---------
| 1 | dictate("commands")          | An exported method of the jeforth VM. This is where the Forth VM receives commands from the outside world. |
| 2 | Word(a[])                    | The common constructor of all Forth words. |
| 3 | nextstring("delimitor")      | Low level tool to get next string from TIB. |
| 4 | nexttoken("delimitor")       | High level tool to get next string from TIB. |
| 5 | panic("msg", boolean:severe) | Prints the error message. |
| 6 | reset(void)                  | Reset the Forth VM to avoid hanging up the computer. |
| 7 | isReDef("name")              | Check if the new word is a re-defined. |
| 8 | mytypeof(x)                  | Improved version of the JavaScript typeof() function. |
| 9 | inner(entry, boolean:resuming) | The loop that runs through a colon definition as fast as possible. |
| 10 | outer(entry) | The loop that walks through the command string from dictate(). |

Above functions may not be seen in a traditional Forth system and that's all of them. Following ones are from common Forth words you probably are very familiar with them already.

| No.   | Built-in function | Description |
--------|----------|---------
| 11 | current_word_list(void) | Gets words[current]. |
| 12 | context_word_list(void) | Gets words[context]. |
| 13 | tick("name") | Find the word object through the given word name. |
| 14 | comma(x) | Comile x into the dictionary. |
| 15 | execute(x) | Execte one word. x can be a word name or a word object or simply a function. |
| 16 | tos(void\|index) | Get a value from the data stack w/o removing it. tos() or tos(0) is the Top of the data stack.|
| 17 | rtos(void\|index) | Similar to tos() but works on the return stack. |
| 18 | pop(void\|index) | Get and remove a value from the data stack. pop() or pop(0) is the Top of the data stack. |
| 19 | push(data,volid\|index) | Push a value into the data stack. push(data) or push(data,0) adds the value to the Top of the data stack. |
| 20 | type("s") | Print the given string to the display. You teach jeforth VM how to do this through the init() exported method. |
| 21 | last(void) | Gets the last defined Forth word. |

#─ The End ─
