A helper for the [RPAN Chat Archive tool by Leslie E. Krause](https://github.com/sorcerykid/rpan_chat_archive) | [[further context]](https://www.reddit.com/r/pan/comments/z1540m/a_much_improved_rpan_chat_archival_tool_for/)

Step 3 of chat_archive_wizard.html sends you to a Reddit search results page & asks you to download each result & rename the download. There were 250 in my case, so nah, I'm automating that 😎

Started out using [microx](https://github.com/uogbuji/amara3-xml)'s find feature to get target XPaths. Knowing one of the posts is to be named `xtd9a1` I did:

```
microx --html --find-text=xtd9a1 Wizard-output.html
html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr/td
html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr/td/nobr/code
```

Examining one result along these lines:

```
microx --html --expr="html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr" Wizard-output.html | head -n 2
```

Gives the following HTML:

```
<tr><th width="5%">#</th><th width="70%" align="left">Post URL</th><th colspan="2" width="
25%">Filename</th></tr>
<tr><td align="center">1</td><td><a href="https://old.reddit.com/r/RedditSets/xtd9a1?sort=
old&amp;limit=500" target="_blank" onclick="abortNavigation( ); return false;">https://old
.reddit.com/r/RedditSets/xtd9a1</a></td><td align="center"><nobr><code><a href="file:///me
dia/uche/Ogbuji%20Media/rpan-backup/rpan_chat_archive-master/tools/chat_archive_wizard.htm
l#" id="xtd9a1.html" onclick="copyFilename( this );">xtd9a1.html</a></code></nobr></td></t
r>
```

Refinement to get rid of the header:

```
microx --html --expr="html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr[td/nobr]" Wizard-output.html | head -n 2
```

And now to isolate the bits we want:

```
microx --html --expr="html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr[td/nobr]" --foreach="concat(td[2]/a/@href, '|', td[3]/nobr/code)" Wizard-output.html | head -n 5
```

Result:

```
https://old.reddit.com/r/RedditSets/xtd9a1?sort=old&limit=500|xtd9a1.html
https://old.reddit.com/r/RedditSets/xnc2it?sort=old&limit=500|xnc2it.html
https://old.reddit.com/r/RedditSets/x64889?sort=old&limit=500|x64889.html
https://old.reddit.com/r/RedditSets/wtpv6x?sort=old&limit=500|wtpv6x.html
https://old.reddit.com/r/RedditSets/wnvqj3?sort=old&limit=500|wnvqj3.html
```

Now we can generate the curl commands we need (with a sleep command in between, to not look like a bad bot). Make sure you change `CodeGriot` to your own Reddit user name.

```
REDDIT_USERNAME=CodeGriot
microx --html --expr="html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr[td/nobr]" --foreach="concat(td[2]/a/@href, '|', td[3]/nobr/code)" Wizard-output.html | python -c "import sys; [ print(f'curl -L -A \"linux.org:rpan-comments:v0.1 (by u/$REDDIT_USERNAME)\" -o {l.split(\"|\")[1].strip()} \"{l.split(\"|\")[0]}\"\nsleep 10') for l in sys.stdin.readlines() ]" > rpan_wiz_download.sh
```

Then to do the downloads (from the `temp` directory set up [per the instructions](https://www.reddit.com/r/pan/comments/z1540m/a_much_improved_rpan_chat_archival_tool_for/)):

`rpan_wiz_download.sh`
