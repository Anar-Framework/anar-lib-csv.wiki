## Options to the CsvParser



this library preserves many of the nice configurable options, changes a few to be more consistent or sensible and adds a number of new ones.  Here is a quick breakdown of those options:


**Default behavior**

By default, fields do not have whitespace trimmed, unbalanced quotes will cause an exception to be thrown, the outer quotes, if present and not escaped, will be removed, and the entire string between the separators will be returned, including whitespace, escape characters and things outside of quotes if quotes are present.

The default separator is comma; the default escape char is backslash; the default quote char is double quote.

In the examples below, the `<<` and `>>` characters are not part of the string - they just indicate its start and end, so whitespace can be "seen" in the input.  Also these are examples are shown as if in a text file - not as they would appear in a Java string.  The outputs are shown with braces to indicate that the output is a `String[]` (if you call `CsvParser#parseLine()`) or a `List<String>` (if you call `CsvParser#parse()`).

    _Input_                                  _Output_
    >>"one", " two " , "3 3",\"four\"<<  =>  [one,  two  , 3 3,\"four\"]


**TrimWhitespace=true**

This changes the default behavior to trim all outer whitespace. Java's `Character.isWhitespace()` method is used to define "whitespace", so it includes CR and LF characters.  Outer quotes are still removed if not escaped.

    CsvParser p = new CsvParserBuilder().
      trimWhitespace(true).
      build();

    _Input_                                  _Output_
    >>"one", " two " , "3 3",\"four\"<<  =>  [one,two,3 3,\"four\"]


**AllowUnbalancedQuotes=true**

This changes the default behavior to accept unbalanced quotes and pass them on to the output, rather than throw an Exception.

If AllowUnbalancedQuotes=false (the default), you will get:

    _Input_          _Output_
    >>one,"""<<  =>  java.lang.IllegalArgumentException: Un-terminated quoted field at end of CSV line

If AllowUnbalancedQuotes=true, you will get:

    CsvParser p = new CsvParserBuilder().
      allowUnbalancedQuotes(true).
      build();

    _Input_          _Output_
    >>one,"""<<  =>  [one,"]


The key meaning of "allow unbalanced quotes" is that no Exception is thrown if the quotes are balanced when the parser gets to the end of the line/tuple.  The first quote that is seen is still considered the start of a quoted field.

Here's an example 

    CsvParser p = new CsvParserBuilder().
      separator('|').
      allowUnbalancedQuotes(true).
      build();

input:

    blah|this is a long name for this" record|blah2

The first `|` seen is interpreted as a field separator, but the second (between "record" and "blah2") is **not** because it is inside a quoted section.  It turns out that the quoted section doesn't have a close quote, but that is allowed since "allow unbalanced quotes" was set to true.

Thus the expected output will be:

    blah
    this is a long name for this" record|blah2



**RetainEscapeChars=false**

By default, escape chars are retained, like so:

    CsvParser p = new CsvParserBuilder().
      quoteChar('\'').
      build();

    _Input_             _Output_
    >>one,'\'\''<<  =>  [one,\'\']  (The escapes are in the string.)

But with

    CsvParser p = new CsvParserBuilder().
      quoteChar('\'').
      retainEscapeChars(false).
      build();

    _Input_             _Output_
    >>one,'\'\''<<  =>  [one,'']

Here it kept the inner quotes.  The outer quotes are removed as normal and the escape chars are removed.


**RetainOuterQuotes=true**

If you want to retain outer quotes that are present in the input, but *not* add them where they were not present, use this setting.

    CsvParser p = new CsvParserBuilder().
      quoteChar('\'').
      retainOuterQuotes(true).    
      build();


    _Input_                       _Output_
    >>one,'\'\'', 'three' <<  =>  [one,'\'\'', 'three' ]



**AlwaysQuoteOutput=true**

If you want the output to always be quoted, regardless of whether the each input field was originally quoted, use this setting:

    CsvParser p = new CsvParserBuilder().
      quoteChar('\'').
      alwaysQuoteOutput(true).
      build();


    _Input_                       _Output_
    >>one,'\'\'', 'three' <<  =>  ['one','\'\'', 'three' ]



**StrictQuotes=true**

This setting informs the parser to only keep characters that lie between unescaped quote chars. This sounds promising and can be useful at times, but it is the trickiest setting and it can have unexpected consequences, so make sure this is really what you want.  Look at the CsvParserTest unit test for many examples.  Here's a straightforward example:

    CsvParser p = new CsvParserBuilder().strictQuotes(true).build();


    _Input_                       _Output_
    >>this, "is","a test" xyz<<  =>  [,is,a test]

Since the first field (`this`) was not in quotes, it is gone.  The extra `xyz` at the end of the third field was not between quotes, so it is also left behind.  This setting has the by-product of trimming whitespace around the outsides of the quotes, but if that is all you want use the `trimWhiteSpace=true` option instead.
   
Here's a more complicated example:

    _Input_                               _Output_
    >>"abc"d"efg",1,"2", w"x"y""z <<  =>  [abcefg,,2,x]
 
Like I said, think carefully if this is the setting you really want.  I retained it from the original Open CSVParser in case others have found it beneficial.


Finally, you can combine any of the above options together.  The CsvParserTest unit tests shows a number of variations.  Here are some examples to give you an idea of how they combine:

    CsvParser p = new CsvParserBuilder().
      quoteChar('\'').
      separator('|').
      trimWhitespace(true).
      retainOuterQuotes(true).
      build();

    _Input_                      _Output_
    >> 'a' |' 'hello' '|c<<  =>  ['a',' 'hello' ',c]

    -------------------------------------------------

    CsvParser p = new CsvParserBuilder().
      retainOuterQuotes(true).
      allowUnbalancedQuotes(true).
      build();

    _Input_                  _Output_
    >>1, \"abc\"def\"<<  =>  [1, \"abc\"def\"]


    -------------------------------------------------


    CsvParser p = new CsvParserBuilder().
      strictQuotes(true).
      retainEscapeChars(false).
      alwaysQuoteOutput(true).
      build();
      
    _Input_                           _Output_
    >>abc',!@#",\""   xyz,<<  =>  [,","",]  field1: empty
                                            field2: ",""
                                            field3: empty


In the last example, note that even with `alwaysQuoteOutput(true)` set, empty results are not quoted, as they could be interpreted as "null".  Only non-empty fields get quoted in the output.
