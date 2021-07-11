
# Table of Contents

1.  [Sunday, 11 July 2021 - GitHub](#org3136ca1)



<a id="org3136ca1"></a>

# Sunday, 11 July 2021 - GitHub

Opted for GitHub as the course platform since I may be arriving too
late to get up to scratch with Lyon's "Schoology" platform. Pro:
opportunity to include Git and GitHub in the course. Con: separate
platform. Another plus - just discovered that Emacs Org-mode renders
as Markdown automatically<sup><a id="fnr.1" class="footref" href="#fn.1">1</a></sup>. 

Figured out how to link the GitHub remote repository (`master`) and
the local repo (`origin`) and update the remote repo from the command
line. In the end, however, I resorted to drag-and-drop addition of the
org-file in question ([1\_overview.org](https://github.com/birkenkrahe/dsc101/blob/main/1_overview/1_overview.org)<sup><a id="fnr.2" class="footref" href="#fn.2">2</a></sup>), because I could not update the
file inside the `1_overview` directory remotely. The best (fastest)
solution would be to set up remote services using Emacs' [magit](https://magit.vc/).

Instead of a forum, students can raise `Issues` in GitHub for
discussion. This is just as good as a forum - except that the
infrastructure is not protected and private. But this also helps to
teach the students netiquette and data literacy when being online in a
professional capacity. Next stop: syllabus!


# Footnotes

<sup><a id="fn.1" href="#fnr.1">1</a></sup> Though the wiki pages cannot be added, they have to be exported
into Markdown, which is a bit of work. Note to self: automate workflow!

<sup><a id="fn.2" href="#fnr.2">2</a></sup> Org-mode insight: to switch off automatic replacement of sub/superscripts, add the
line `#+OPTIONS: ^:nil` at startup.
