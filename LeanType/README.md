# LeanType expansions

The .txt file in this directory contains regex-based expansions for [LeanType keyboard][leantype]. To add them go to `Text Expander -> Bulk Editor` and insert contents of this file. Here we mention the most useful features of this configuration.

Instead of using LeanType text editing panel, make text editing be like a coding on your mobile!

[leantype]: https://github.com/LeanBitLab/LeanType

## Phone number formatting

Currently just Russian numbers are supported. But it might be expected in the future. To use this expansion type phone number starting with +7 or 8 without any spaces and get it formatted this way:

```txt
+7 XXX XXX XX XX
```

, like:

```txt
+7 923 242 93 12
```

## String swapping

It's possible to swap from 2 up to 4 words via a simple command `.swap{count}`, where `count` defines number of words starting from the current one. To make it simple when we write:

```txt
... Emily Lana.swap2
```

we want `Emily` and `Lana` to be swapped. It's crucial to note that when command name is typed to the end it's executed and we end up with:

```txt
... Lana Emily
```

When we swap 3 words the middle one is left standing on the same position, when four they reverse their order:

```txt
... word1 word2 word3 word4
```

become:

```txt
... word4 word3 word2 word1
```

## Parenthesis unwrapping

Besides that it's possible to get rid of several levels of parenthesis and square brackets at once (up to 9 nesting levels) like this:

```txt
((Emily)).unwrap
```

which will be transformed to:

```txt
Emily
```

## String repetition

Not to copy-paste string manually we implemented commands which allow to repeat string quiet easily like this:

```txt
... word.2x
```

resulting in:

```txt
... wordword
```

General command syntax is: `.{count}x`, where `count` defines number of preceeding word repetitions and varies from 2 up to 9.

Besides duplicating words without any delimiters its quiet possible to do it with them in the following manner: `..{delimiter}{count}x`, where `delimiter` is any character sequence what repeated words will be joined by. Type:

```txt
... Emily..,3x
```

and get:

```txt
... Emily,Emily,Emily
```

## Colorful emoji

To access colorful hearts, circles and squares use one of the following syntaxes:

- `.heart.{color}`, where `color` is one of:
  - red
  - pink (just available for hearts)
  - orange
  - yellow
  - green
  - blue
  - cyan (just available for hearts)
  - puple
  - brown
  - black
  - gray (just available for hearts)
  - white
- `.circle.{color}`, where `color` is one of:
  - red
  - orange
  - yellow
  - green
  - blue
  - puple
  - brown
  - black
  - white
- `.square.{color}`, where `color` is the same as for `circle`

For instance to get a red heart type:

```txt
.heart.red
```

and obtain:

```txt
❤️
```

## Greetings

To quickly greet people we implemented the following expansions:

- `.gm`: good morning
- `.ga`: good afternoon
- `.ge`: good evening
- `.gn`: good night

## Example

To get 5 blue hearts do this:

- type `.heart.blue` to get the blue heart itself
- type `.5x` right after 💙 to duplicate it 5 times
