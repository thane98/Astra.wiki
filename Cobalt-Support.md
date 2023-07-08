Astra supports editing a single [Cobalt](https://github.com/Raytwo/Cobalt) mod. Specifically, Astra has the following behaviors around Cobalt mods:
* Load a patch file **instead of** a bundle from LayeredFS or the base game if it's present. This means the patch file should contain all entries you expect to appear in the editor.
* Load MSBT files from the Cobalt MSBT directory when present.
* Save patch files back to the patch directory as XML.
* Save files which Cobalt does not support to the Data/LayeredFS directory as bundles.
* Save updates + new entries to a single Cobalt MSBT if selected during project set up.