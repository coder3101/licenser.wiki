`licenser update` applies the license headers in all the source files that you want it to. By default this header is picked from the standard header that a license says to apply. In case there is no standard header in a license such as Boost Software License or other such license, Licenser applies a normal header mentioning your copyright and emails.

If you want to customize the header text that you want licenser to apply, in your sources you can do so by putting a **`.header`** file in the top of the directory. It is a text file with Your text and placeholders that will be placed in the header of the every source it affects.

#### A Sample .header

Suppose you want to apply following text as header in all your sources.

```
Copyright(c) Ashar 2018-2019 <ashar786khan@gmail.com>
Licenser is licensed under GPLv3. 
You have to publish your source code, with same license incase you modify it for your needs.
Also
Don't blame me if you blow up things.
```

The default/standard License header of GPL is not even close to this one. In order to apply such text as header needs a `.header` file placed in your root of project with following content:

```
Copyright(c) %AUTHOR% %YEAR_FROM%-%YEAR_TO% <%EMAIL%>
%PROJECT% is licensed under GPLv3. 
You have to publish your source code, with same license incase you modify it for your needs.
Also
Don't blame me if you blow up things.
```

The text surrounded by `%` are called `Placeholders` in licenser licenses, these texts are replaced by licenser from the `licenserrc` file. The complete list of valid Placeholders are:

| Placeholder Text | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| AUTHOR           | Replaced with the name of the author as mentioned in configuration file |
| EMAIL            | Replaced with the email of the author as mentioned in configuration file |
| PROJECT          | Replaced with the name of the project as mentioned in configuration file |
| YEAR_FROM        | Replaced with the start year of project as mentioned in configuration file |
| YEAR_TO          | Replaced with current year if `%YEAR_FROM%` < `CurrentYear` otherwise empty |

#### Different .header for different files/directory 

Suppose your project structure is as follow

```
src/
   moduleA/
          foo.c
   moduleB/
          bar.c
   main.c
   util.c
.licenserrc
```

Suppose you want to apply a different header for module A than rest of the other files. You will create 2 `.header` at two places and resulting structure would be:

```
src/
   moduleA/
          foo.c
          .header
   moduleB/
          bar.c
   main.c
   util.c
.licenserrc
.header
```

The outer `.header` will be overridden by inner `.header` when `licenser update` enters `moduleA` directory. This way if your project is maintained by many people who prefer different styles, you can have it.