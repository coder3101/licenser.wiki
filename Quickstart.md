### Verify the Installation

Run this command, it should check and report back the version.

```bash
licenser --version
```

if command fails it means either licenser was not correctly added to PATH, or that some dependencies are missing. Please check that for yourself, in such cases, it is advised to compile licenser from source. Please check [Building from Source](https://github.com/coder3101/licenser/wiki/Building-from-Source)

### Adding a Licenser to your project

Enter your project root directory (usually where .git exists) and initiate a `licenserrc` file. In order to do so, run this command 

```bash
licenser init
```

Licenser will now start to ask some information like your name and other stuff. If you want to skip those interactive initiation, you can run following.

> In newer version, Licenser will pick your email and name from `gitconfig` if they exists as default

```bash
licenser init --author "YourName" \
			  --email "youremail@domain.com" \
			  --year 2019 \
			  --license "MIT" \
			  --project "ProjectName" \
			  --ongoing 	  
```

The above command will create a `.licenserrc` in the current working directory and a `LICENSE` text file corresponding to the license that you had selected. For More information about it check [.licenserrc](https://github.com/coder3101/licenser/wiki/licenserrc)

#### Adding `Ignore` and `Only` Configuration (Optional but Recommended)

There are two configuration files that are used to control how the `licenser update` will affect the files. So let's assume your project is a C++ based project with files containing *cpp* , *py* and  *hpp* files and a directory called `third_party` that contains your dependencies in the source tree.

Open up your text editor and create a file named `.licenseronly` in project root and fill it with following contents, of course you can omit comments

```
# These are comments for your convenience
# Below lines instruct licenser to only apply to file extension

*.cpp
*.py
*.hpp

# You can also apply to just one file if you specify the file name like
# main.cpp
# Only applies update to main.cc in licenserrc root.

# You can also apply to a directory like
# src/
# Only applies update to directory src

```

The above file tells licenser that it will only apply update to files that have extension like `hpp`, `cpp` and `py`. Makes sense isn't it? You only apply license header to your source files not on your editor's auto-generated configuration file.

> If you do not create this file, licenser will try to add license header to all files starting project root

Now, it looks good but wait, you do not want the contents of `third_party` getting changed those are your dependencies not projects. So, let's create a file to tell licenser to ignore that directory.

Open your text editor and create a file named `.licenserignore` in the project root and add following contents

```
# These are comments for your convenience
# Below lines instruct licenser to ignore third_party directory
third_party/

# You can also apply to just one file if you specify the file name like
# .travis.yaml


# You can also apply to all extensions like
# *.conf
# *.cache
# *.xml
```

> **LICENSERIGNORE Rules get priority in-case of conflicts over LICENSERONLY**

You can have different Licenser `Only` and `Config` rules for different directories, Each rule encountered previously is overridden by previous licenser rules. For More information please check [.licenserignore](https://github.com/coder3101/licenser/wiki/licenserignore) and [.licenseronly](https://github.com/coder3101/licenser/wiki/licenseronly)

Now we are ready.

### Applying License Headers

Let's apply licenser headers to our sources. If you want to apply a different header than the standard license provided, Please Read [Custom Headers](https://github.com/coder3101/licenser/wiki/CustomHeader). For the Quick start we leave it,

Apply the license header by running from project root

```
licenser update --prefer-multiline
```

or

```
licenser update 
```

If you pass `--prefer-multiline`, then multi-line style comments are used to write header comments provided the language has it, in case of Python it has no effect as Python does not have multi-line comment delimiters. 

> This command will remove any existing license header from your sources. So, even if you had something, it would be removed before we apply update, also extra white-spaces and new lines are trimmed from top and bottom of each sources.

You are done !!!

For more things please check on the right side or run `licenser help` on your CLI.