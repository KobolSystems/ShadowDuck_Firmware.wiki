<p align="justify">
The Shadow Duck utilizes ported and modified firmware from the USB Nova by Spacehunn Tech. USB Nova's script language is compatible with Ducky Script (1.0), with added and expanded functions and keys. For a comprehensive Ducky Script reference, visit http://docs.hak5.org/ or https://usbnova.com/docs/scripting/basics.
</p>

# Quick Breakdown
Let's analyze each line of this payload to understand its structure and functionality.

Each line of an original DuckyScript 1.0 payload is executed sequentially. A line can include a comment, a delay, or a key (or combination of keys) to press. That's all there is to it.

1. **REM** stands for Remark and is used to add a comment to the payload, such as a title or the author's name.
2. **DELAY** pauses the execution of the payload for a specified duration, measured in milliseconds.
3. **STRING** simulates typing the given characters (a-z, 0-9, punctuation, and special characters).
4. **ENTER** is a special key that can be pressed, similar to other keys like **TAB**, **ESCAPE**, **UPARROW**, or even **ALT F4**.

A comprehensive list of special keys can be found in the keystroke injection section. These keys are named intuitively, such as **BACKSPACE**, **HOME**, **INSERT**, **PAGEUP**, **F11**, and others.


## Comments

**_REM_**

The REM command does not perform any keystroke injection functions. REM gets its name from the word remark. While REM may be used to add vertical spacing within a payload, blank lines are also acceptable and will not be processed by the compiler. 

```
REM This is a comment 
```

**_REM_BLOCK_**

Defining a comment block is simple! Start the comment with REM_BLOCK and end the comment with END_REM; everything in between will be considered a comment without the need to prepend every new line with REM. Comment blocks can be especially useful when you have multiple lines to be included in a single comment or want to retain formatting. 

```
REM_BLOCK DOCUMENTATION 
        USAGE: 
            Place at beginning of payload (besides ATTACKMODE) to act as dynamic 
            boot delay 
     
        TARGETS: 
            Any system that reflects CAPSLOCK will detect minimum required delay 
            Any system that does not reflect CAPSLOCK will hit the max delay of 3000ms 
END_REM 
```

## Delays
Most people type around 40 words per minute, while hackers might type faster, around 100-120 words per minute. However, this speed is still very slow compared to how quickly computers process information.

When we type commands on a keyboard, there's a natural delay because humans are much slower than computers. Even our fastest typing is no match for modern computers processing billions of instructions every second.

**_DELAY_**
The DELAY command instructs the Shadow Duck to momentarily pause the execution of the payload. This is useful when deploying a payload which must "wait" for an element — such as a window — to load. The DELAY command accepts the time parameter in milliseconds.

```
DELAY <time in ms>
```

## Keystroke Injection

**_STRING_**
The STRING command keystroke injects (types) a series of keystrokes. STRING will automatically interpret uppercase letters by holding the SHIFT modifier key where necessary. The STRING command will also automatically press the SPACE cursor key, however trailing spaces will be omitted.

```
STRING The quick brown fox jumps over the lazy dog
```

**_STRING_**
The STRINGLN command, like STRING, will inject a series of keystrokes then terminate with a carriage return (ENTER).

```
STRINGLN      _      _      _      USB       _      _      _
STRINGLN   __(.)< __(.)> __(.)=   Rubber   >(.)__ <(.)__ =(.)__
STRINGLN   \___)  \___)  \___)    Ducky!    (___/  (___/  (___/
```

**_STRING BLOCKS_**
STRING blocks can be used effectively to convert multiple lines into one without needing to prepend each line with STRING
STRING blocks strip leading white space and ignore new lines!

```
STRING
    a
    b
    c
END_STRING
```

