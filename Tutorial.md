# Tutorial
## List of commands
Here is a list of commands along with their arguments:<br/>
`H`<br/>
`Q`<br/>
`E error`<br/>
`X code`<br/>
`S`<br/>
`P message`<br/>
`B`<br/>
`V value`<br/>
`W index`<br/>
`I input_message`<br/>
`A num1,num2,operator,savemode`<br/>
`# comment`<br/>
`R`<br/>


## `H`
Prints "Hello, World!".
## `Q`
Prints the source code of the compiler.
## `E error`
Throws an error. The `error` argument is used to add a message to the error that specifies the type of error.
## `X code`
Executes some Python code. The `code` argument is used to specify the code. Use `var[x]` to get the xth variable value. `0` indicates the first value.
## `S`
Stops the programme.
## `P message`
Prints a message. The `message` argument is used to specify the message.
## `B`
Prints "Banana! Num num num num num!".
## `V value`
Saves a value to the variable list. The `value` argument is used to specify which value to save.
## `W index`
Gets a value from the variable list and prints it. The `index` argument is used to specify which variable value. `0` indicates the first value.
## `I input_message`
Obtains user input and saves it as a variable value. The `input_message` argument is used to display a message when requesting user input.
## `A num1,num2,operator,savemode`
Performs an arithmetic operation on two numbers. The `num1` and `num2` arguments are used to specify the numbers. The `operator` argument is used to specify the operation (`1` is addition, `2` is subtraction, `3` is multiplication, `4` is division). The `savemode` argument is used to specify where to save the answer (`1` prints the value, `2` adds the value to the variable list).
## `# comment`
Does nothing. This is just so you can add comments to your code. The `comment` argument is used to specify the comment inside the code.
## `R`
Prints the source code of the Banana Golf programme.