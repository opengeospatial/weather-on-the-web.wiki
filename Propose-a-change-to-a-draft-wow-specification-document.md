# Propose a change to a draft of a Weather on the Web specification document
GitHub is used to develop the specification(s) using the following process:

* The **"master"** branch is the **editors'** draft.

* To propose a change, edit the AsciiDoc files for the draft document in a branch of the master branch.
  * the files of the master branch are structured so that each deliverable has its own folder:
    * [Use Cases](https://github.com/opengeospatial/weather-on-the-web/tree/master/use-cases)
    * [Business Case](https://github.com/opengeospatial/weather-on-the-web/tree/master/business-case)
    * [Core Specification](https://github.com/opengeospatial/weather-on-the-web/tree/master/Specification)
  * If you want to propose multiple changes, use separate branches so that the working group can discuss and accept or reject changes individually.
* Commit the changes to a branch on GitHub.
* Create a pull request for the branch and submit it. 

**Note:** The pull request template specifies the need to include an informative **_Description_** and **_Change Type_** (use [x] to select). Please also set the reviewer to: **weather-on-the-web_project_team** and finally select an appropriate label.


* The sub-group will discuss pull requests. Approved pull requests will be merged by the editors. The editors will also regenerate the HTML document to keep the AsciiDoc and HTML versions of the editors' draft in sync.

Non-contentious requests will be addressed here in Github, but if issues need discussing, this will be done in the regular OGC Met-Ocean Domain Working Group telcos organised through the OGC Portal using GoToMeeting and advertised via the OGC Met Ocean mailing list meteo.dwg@lists.opengeospatial.org .

These telcos will also be used to report progress.

Important or difficult issues will be discussed at face-to-face meetings of the Met Ocean Domain WG at the OGC quarterly Technical Conference. Remote access using GoToMeeting will also be available for these sessions.

# How to submit pull requests
This assumes that you are familiar with git and GitHub. GitHub offers training courses, for example, Introduction to GitHub.

One of the following two workflows are recommended. In both cases the AsciiDoc and other files are edited locally in a branch. The difference is whether the git command line interface is used or the GitHub Desktop tools.

# Use the GitHub Desktop tools
The steps below link to a tutorial from GitHub. Please keep in mind that you will not edit pages of some website, but the AsciiDoc files of the WFS standard.

* Install GitHub Desktop
* Clone the Repository, use https://github.com/opengeospatial/weather-on-the-web as the repository
* Create Local Branches
* Make Local Changes, ignore the specific discussion related to GitHub Pages.
* Add Local Commits
* Open a Pull Request

**Note** that as the editors' draft is updated after the merge of a pull request into the master branch, you should update your [local copy](https://services.github.com/on-demand/github-desktop/push-with-github-desktop) making new edits to lower the risk of conflicts.

# Use the Git command line interface
If the Mac Git Bash command-line tool is preferred, consider learning the steps described at the [Code School Git Tutorial](https://try.github.io/levels/1/challenges/1).