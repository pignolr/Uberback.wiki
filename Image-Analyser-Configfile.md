The Image Analyser can be configured with the config file `Config/PerspectiveTextAnalyserConfig.xml`.
If this file doesn't, it will be generated automatically.
This config file allow to set the languages that can be analysed without a translation and to set the value that triggers the diffente flags.

***
The config file is a xml file.

The root of the config file is `config` that a node child `languages`.

The node `languages` contains the languages that can be directly analysed as child node `language`.

Attribute of `language`:
* `name`: the code language (ISO 639).

The node `language` contains children node `category` that correspond to the different categories that we want to detect.

Attribute of `category`:
* `name`: Name of the category of flag
* `value`: Minimum value that will trigger the flag

***
Example config file: 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
  <languages>
    <language name="en">
      <category name="TOXICITY" value=".80"/>
      <category name="SEVERE_TOXICITY" value=".60"/>
      <category name="IDENTITY_ATTACK" value=".60"/>
      <category name="INSULT" value=".60"/>
      <category name="PROFANITY" value=".80"/>
      <category name="THREAT" value=".60"/>
      <category name="INFLAMMATORY" value=".60"/>
      <category name="OBSCENE" value=".9"/>
    </language>
      <language name="fr">
      <category name="TOXICITY" value=".80"/>
      <category name="SEVERE_TOXICITY" value=".60"/>
    </language>
    <language name="es">
      <category name="TOXICITY" value=".80"/>
      <category name="SEVERE_TOXICITY" value=".60"/>
    </language>
  </languages>
</config>
```