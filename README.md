# GLPI Contributions – Student Project (ADSILLH Bachelor's Degree)
This repository documents my contributions to the open-source software GLPI, carried out as part of my tutored project in the ADSILLH professional bachelor's degree at the University of Bordeaux (2026-2027).
🐞 Fixed bug: inventory import failure (MySQL error 1406)

Affected version: GLPI 11.0.12

The problem

When importing an inventory, the import failed if a process command line was too long. MySQL returned the error 1406 – Data too long for column 'cmd', and the import stopped.

What I did
Installed GLPI 11.0.12 locally
Reproduced the bug with an inventory containing a very long process command
Analyzed the error: the cmd column was too small for some commands
Proposed a fix: change the cmd column type to LONGTEXT
Outcome

✅ The fix was validated by the GLPI maintainers and merged into the project.

Issue: (https://github.com/glpi-project/glpi/issues/25948#issuecomment-7208170160)
Merge pull request:https://github.com/glpi-project/glpi/commit/cafc0e018b3ef1ba77ebd35bb9ee121c47dbd2f8

📁 Repository contents

Folder	        Contents
installation/	  My notes on installing GLPI locally
reports/	      My issue reports shared with my team and professor

🛠️ Skills used
PHP · MySQL / MariaDB · Linux · Git & GitHub · Debugging · Open-source contribution

Maëlys – ADSILLH Bachelor's Degree, University of Bordeaux
