You need to compile it with [Go](https://golang.org) tools. The usual way is

    go get github.com/shibe2/sklt

This should produce the executable at \~/go/bin/sklt ("\~" denoting your home directory). Now you either put the executable in PATH or just specify the full path in the configuration.

If you want to use the translation table, copy the layouts.tsv somewhere (for example, in \~/.config/sklt) and edit it, or create a new file with just the layouts that you use, or just use the default one. You can edit it with a plain text editor or a spreadsheet program that can import and export TSV.

Replace the status_command in your sway configuration with SKLT command line. Example:

    bar {
        position top
    
        # When the status_command prints a new line to stdout, swaybar updates.
        # The default just shows the current date and time.
        status_command ~/go/bin/sklt -x ~/go/src/github.com/shibe2/sklt/layouts.tsv
    
        colors {
            statusline #ffffff
            background #323232
            inactive_workspace #32323200 #32323200 #5c5c5c
        }
    }