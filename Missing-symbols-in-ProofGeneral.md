**Problem:** In Windows: Some symbols in formulas shown in ProofGeneral (both in `.qrhl` files and in the goal display) are missing and replaced by little boxes with numbers. (Examples of affected symbols: `ℭ𝔩𝔞`,`»`,`⟦⟧`,`≡𝔮`,`⊤`,`⋅`,`÷`,`≤`)



**Solution:** (Tested in Windows 11, other Windows versions should have similar mechanisms.) 

Quick solution: In Emacs, open the menu *Options->Set Default Font...*. 
Select the font *Cambria Math* (which hopefully is already present on your system).
This allows to quickly test whether the problem can be resolved (or whether a different font is suitable).
However, it is not permanent and makes the whole text non-monospaced.

Permantent solution: Add the line
```
(set-fontset-font "fontset-default" nil "Cambria Math" nil 'append)
```
to your `.emacs` file (usually in `C:\Users\<username>\AppData\Roaming`.
This sets the font *Cambria Math* as a fallback for unknown characters.
(Of course, you can also add any other sufficiently complete Unicode math font here.)
