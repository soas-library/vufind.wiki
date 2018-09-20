Open-source VuFind software [https://vufind-org.github.io/vufind/](https://vufind-org.github.io/vufind/) (developed by Villanova University's Falvey Memorial Library) is used as the OPAC and resource discovery service for SOAS Library. The main catalogue is available at the URL: [https://library.soas.ac.uk](https://library.soas.ac.uk)

This page collects notes and instructions on SOAS Library's VuFind search and discovery service.

For updates and support with VuFind, join the vufind-general@lists.sourceforge.net and the vufind-tech@lists.sourceforge.net mailing lists at [http://sourceforge.net/p/vufind/mailman/](http://sourceforge.net/p/vufind/mailman/). Thorough documentation and manuals on VuFind can be found at [https://vufind.org/wiki/](https://vufind.org/wiki/).

# 1.0: VuFind application

## 1.1: Servers

VuFind is installed on three servers for dev (vfdev01), UAT (vftest01), and live (vfprod01). 

The intended change management process is to develop new features or customisations on vfdev01, transfer the code to vftest01 for testing and UAT, and then transfer the code to vfprod01. GitHub is used for version control and transferring files. To commit changes on the dev server:

`git commit -a --author="SimonXIX <sb174@soas.ac.uk>" -m "Changes to header"`

`git push origin [BRANCH_NAME]`

To retrieve changes in the UAT server:

`git fetch origin`

`git reset --hard origin/[BRANCH_NAME]`

To merge changes from a dev branch into the master 'soas' branch, merge [BRANCH NAME] into soas via pull request: [https://help.github.com/articles/merging-a-pull-request/](https://help.github.com/articles/merging-a-pull-request/) 

