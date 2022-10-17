**Description:** In **Windows**, when double clicking `proofgeneral.ps1` (or `proofgeneral`), nothing happens. (Or a console window appears and disappears very quickly.)

**Solution:** Check whether both Java and Emacs are in the path. (For that, start `cmd` (Command Prompt), and type `java` and `emacs` and see if it works.) If not, install Java and Emacs and include them in the path. Then try again.

**If this doesn't work:** Run `cmd`, goto the installation directory, and run `proofgeneral.ps1`. This allows you to see the error messages. If this does not help, you may want to open an [[issue | https://github.com/dominique-unruh/qrhl-tool/issues]].