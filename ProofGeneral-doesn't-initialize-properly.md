## Problem
You can open Emacs via the `proofgeneral.sh/.ps1` command or similar, but `.qrhl` files are not loaded as proof scripts.

## Solutions

* There might be a conflict between your `.emacs` configuration file and the contributed ProofGeneral. (Especially if you load ProofGeneral via `proofgeneral.sh/.ps1`.) Try adding the `-q` command line parameter (run, e.g., `proofgeneral.sh -q` in the shell). This disables your local configuration.

* Try installing/invoking ProofGeneral via a different method (see [invoking ProofGeneral](https://dominique-unruh.github.io/qrhl-tool/proofgeneral.html)).
