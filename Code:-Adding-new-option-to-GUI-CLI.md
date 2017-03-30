### Files of interest for new GUI or CLI options.

* https://github.com/alexrj/Slic3r/blob/master/xs/src/libslic3r/PrintConfig.hpp
   * Basic definition with type.
* https://github.com/alexrj/Slic3r/blob/master/xs/src/libslic3r/PrintConfig.cpp
   * Default values
* https://github.com/alexrj/Slic3r/blob/master/slic3r.pl#L250
   * Usage instructions for CLI
* https://github.com/alexrj/Slic3r/blob/master/lib/Slic3r/PresetEditor.pm
   * GUI enable/disable routines
* https://github.com/alexrj/Slic3r/blob/master/lib/Slic3r/Config.pm
   * Configuration validation processing


* https://github.com/alexrj/Slic3r/blob/master/lib/Slic3r/GUI/Preferences.pm
   * GUI panel that controls the Preferences dialog.

### Other notes
* Once an option has been added to the PrintConfig, and populated it is available in under the config object in Perl. 