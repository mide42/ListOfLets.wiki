## Importing repository as Eclipse project

The repository contains a *".project"* file for importing it as project with Eclipse ( Menu *"File | Import ... "*, project type *"Existing Projects into Workspace"* under folder *"General"*). 

<br>

## Preview of markdown content with Eclipse plugin

There is an Eclipse plugin named [*"GitHub Flavored Markdown viewer plugin for Eclipse"*](http://marketplace.eclipse.org/content/github-flavored-markdown-viewer-plugin-eclipse) which can be used for viewing the markdown files as formatted output. Right-click the file in Eclipse's *"Project Explorer"* and choose option *"Show in GFM view"* (*"GFM"* stands for *"GitHub Flavored Markdown"*). The view which shows the HTML output of the markdown file has also a reload button. 

Please note that invoking this view will generated a HTML file in the project's folder, e.g. *".README.md.html"* for *"README.md"*. The file name of the HTML file starts with a single dot, so its a hidden file on Unix-like systems (e.g., Linux).