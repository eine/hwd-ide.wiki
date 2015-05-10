<p align="center">
<a href="http://git-scm.com/"><img src="http://git-scm.com/images/logo@2x.png" width="350"/></a>
</p>

[GitExtensions](https://github.com/gitextensions/gitextensions)

# Analysis

[Mapping authors](http://git-scm.com/docs/git-shortlog)

 + [gitinspector](https://code.google.com/p/gitinspector/), which requires Python, is a statistical analysis tool with multiple ouput formats.
  + `gitinspector.py -wTHlr -f m,tex,png,mat,txt -F html path-to-repo > path-to-output`
 + [gource](https://github.com/acaudwell/Gource), is an OpenGL-based 3D visualisation tool.
  + `gource --key 1024x768 --seconds-per-day .5 --auto-skip-seconds .2 --font-colour 000000 --hide filenames --hash-seed 69 path-to-repo`
 + [git_stats](https://github.com/tomgi/git_stats) is a statistics generator that uses Ruby and outputs dynamic HTML.
 + [git-cal](https://github.com/k4rthik/git-cal), a github like contributions calendar on terminal written in Perl.
 + [git-stats](https://github.com/IonicaBizau/git-stats) uses JavaScript and outputs a GitHub-like contributions calendar, but locally.
 + GitStats, a statistics generator at [GitHub](https://github.com/hoxu/gitstats) and [SourceForge](http://gitstats.sourceforge.net/), uses Python, JavaScript, Perl and CSS, and outputs static HTML.
 + [gitstat](http://sourceforge.net/projects/gitstat/) is a static HTML-based statistics and monitoring system.

# Merge

    [merge]
    	tool = winmerge
    [mergetool "winmerge"]
    	cmd = "'C:/Program Files (x86)/WinMerge/WinMergeU.exe'" -u -e "$LOCAL" "$REMOTE" "$MERGED"
    [diff]
    	tool = winmerge
    [difftool "winmerge"]
    	cmd = "'C:/Program Files (x86)/WinMerge/WinMergeU.exe'" -u -e "$LOCAL" "$REMOTE"