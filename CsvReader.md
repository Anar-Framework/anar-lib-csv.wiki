### CsvReader


the separator or delimiter, the escape char and the quote char are configurable.

this library preserve many of the nice configurable options, changes a few to be more consistent or sensible and adds a number of new ones.  Here is a full listing of the options and their defaults:


    |----------------------------+---------|
    | Option                     | Default |
    |----------------------------+---------|
    | separator                  | `,`     |
    | quoteChar                  | `"`     |
    | escapeChar                 | `\`     |
    | trimWhitespace             | false   |
    | allowUnbalancedQuotes      | false   |
    | retainOuterQuotes          | false   |
    | alwaysQuoteOutput          | false   |
    | strictQuotes               | false   |
    | retainEscapeChars          | true    |
    | multiline                  | false   |
    | supportRfc4180QuotedQuotes | false   |
    | threadSafe                 | false   |
    |----------------------------+---------|


```java
// create CsvReader with default CsvParser and skips no header lines
FileReader fr = new FileReader("src/test/resources/basic.csv");
CsvReader csvr = new CsvReader(fr);

// create custom parser via CsvParserBuilder
// and custom reader via CsvReaderBuilder, specifying the custom parser
// to skip 1 header line and passing it the FileReader
FileReader fr = new FileReader("src/test/resources/basic.csv");
CsvParser p = new CsvParserBuilder().trimWhitespace(true).retainEscapeChars(false).build();
CsvReader csvr = new CsvReaderBuilder(fr).skipLines(1).csvParser(p).build();
  
// now read until all records are exhausted
String[] toks;
while ((toks = csvr.readNext()) != null) {
  // toks[] is an array of values from the line
  System.out.println(toks[0] + toks[1] + "etc...");
}
```