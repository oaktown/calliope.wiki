Bill's brain dump 

A few high level points before we got into it:
- You've been taught "don't repeat yourself," but I'm going to say to repeat yourself! 
- Don't use channels all over the place.

VSCode
Go tooling: we're missing some so we gotta install.
analysis tools
golint
VS Live Share - vscode extension

We're looking at gmailservice

Data Semantics
- Should copies of this data go all over this program? Or should we have only one copy of the data? 
- One of the first things I go over, for two days, in my classes.
- We're using pointer semantics for our gmail service. We are saying 
- Line 22 has a code smell: there is almost no reason to use the built-in function new. It's legacy: they had it in the beginning and cant get rid of it now, but i'd prefer we stay away from it. all it does is give a value and return its address. any time we're doing that construction, i want to do that construction just once, and do it using what i call our value semantics. i don't want to be using pointer semantics at all when doing this kind of construction. 
- there's another thing that becomes important to me: you did contruction on line 24, then you set a field later on in the code. this is a bad practice: you did construction, but only partially. if we end up returning (which we're not here, but in general), we could return a partially initialized value. 
- use a local variable for everything we need first and then construct it later.

there's a godoc url online: godoc.org 
put your url in there and you'd see how your code has been transformed into documentation
so in those comments, use proper grammar and punctuation and everything. 
golinter will create some standards around that

let's talk about gopath 
- the imports have github.com/org/proj
- go to your gopath 
- context: google has a single repo. 
- src: where all your source has to be. pkg: every time you run go build, compiler goes through every single folder, every fold3re is a static library. pkg is a cache to speed up the build on the next run. bin is where things that get installed, or you use go get.
- go get downloads the repo, clones it, and runs go install on it, which causes the bin folder to have binaries. 
- you're supposed to put gopath/bin to your main path. whatever shell you're using, when you set your gopath, also add gopath/bin or other things won't work. TODO
- go get downloads repo by source based on entire url. 
- src folder has a github.com. you can delete calliope sibling. do this: `go get -u github.com/oaktown/calliope` ... this is how people are going to get the project. now navigate inside github.com and you'll see oaktown. 
- the `-u` says update (use it for the first time anyway)
- you need to be working on this code base inside of src/github.com/oaktown/calliope
- when you add an import, it's already a relative path to your gopath
- to make sure everybody can build this, everything needs to be relative to your gopath. 
- all the imports should be like this. but the only way this is gonna work locally is to move everything into 
- delete oaktown. now do `go get -x -u github.com/oaktown/calliope` where `-x` is like verbose. at the end i'tll do a clone. 
- for an open source project, what you'll want to tell people is use go get. 

for a new project, what i do is:
- create a repo 
- add a license file or readme
- issue a go get and start working

=)

if you do just `go get` inside a folder, it'll grab everything

don't gitignore the vendor folder! the dependencies are part of the source code of the project to reproduce the build. `dep ensure` should only be run by us. that's how we get reproducible builds in go. 
- we are used to using a package manager to lock versions and not checking in vendor. bill recommends not this.
- one thing dep does for us is prune (automatically, we think)

