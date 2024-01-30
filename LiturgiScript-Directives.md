It is important to note that to properly understand any of this, you must know what a **directive** is in LiturgiScript, as well as the basic structure of an **argument field**. To learn this, read the article on the [[Structure of a Script Instruction]].

## apnd
Copies the contents of the **source variable** (which here is the deck variable named before the first colon of the argument field) onto the _end_ of the **destination variable** (which here is the variable named between the first and second colons). This will result in the new value of the destination variable being its former contents _plus_ the value of the source variable.

For example:

    :apnd:var1:var2:

If the value of **var1** was previously “alpha” and the value of **var2** was previously “beta” — now the value of **var1** will still be “alpha” and the value of **var2** will now be “betaalpha”.