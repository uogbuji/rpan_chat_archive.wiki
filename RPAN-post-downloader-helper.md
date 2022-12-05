Step 3 of chat_archive_wizard.html sends you to a Reddit search results page & asks you to download each result & rename the download. There were 250 in my case, so nah, I'm automating that 😎

Started out using [microx]()'s find feature to get target XPaths. Knowing one of the posts is to be named `xtd9a1` I did:

```
microx --html --find-text=xtd9a1 Wizard-output.html
html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr/td
html/body/center/table/tbody/tr/td/form/div/div/table/tbody/tr/td/nobr/code
```

