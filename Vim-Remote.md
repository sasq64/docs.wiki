Vim supports a _remote protocol_ that lets you talk to and open files in an already running Vim session.
This functionality needs some kind of windowing support, so to make it work in an OSX terminal, you need to build with with X11 support just for this.

```brew install vim --with-client-server``` will suffice, as that option implies ```--with-X11```

With a working client-server vim you can do

```vim --servername VIM```

to start the vim that can listen to commands and then

```vim --remote <filename>```

to open a file in that vim.

To use this feature with iTerms smart click, I first set up the alias;

```alias vim='vim --servername VIM'```

And configured _Semantic History_ in Iterm as:

**[Run command...]** `/usr/local/bin/vim --remote "\1"`

...and now I can Command-click filenames in errors to open them in my running Vim session.

