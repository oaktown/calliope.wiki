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

## everything in go is passed by value

- there are two types of data: there's the value itself, but the address itself is data. 
- everything is passed by value. there's no concept of a reference here. we just gotta keep that clear.
- there's a class of types we call the reference types. map, channel, some others. they're reference types because their value has a pointer underneath that's sharing the larger data structure. we use our value semantics for those things, in other words everyone gets their own copy of their channel variable.... they get their own copy of the pointer, but the pointers all point to the same thing. 
- ahahaha omg. it's like i'm making a bunch of copies of a sign, and everyone gets their own copy of the sign, but all the signs point to the same thing lol 

the question is: is this a piece of data that everyone gets their own copy of, or should it be shared? 
machines are very fast at copying data now. 
what you have to ask yourself: this elasticsearchjson value, whatever it is, should everyone gt their own copy? or should it be shared? i don't now enough about the problem yet to give an answer. if you don't know enough, you always fall on the side of pointer semantics, because not everything technically can be copied. 
- therefore, for now, use pointer semantics (until we find out that we should use value semantics). 
- so have only one, and not ev3erybody gets their own copy; it's gonna be shared. 
- even if it's read-only, the question "should everyone g3et their own copy" is still valid. we say no actually? because the q uestion is around mutation. if i mutate it, should the mutation be isolated just to me? or should it happen for everybody? we're drafting code here and we can decide later. 

everything's mutable (unless you implement value-semantic mutation. if you've ever used append function, append gets its own slice value and returns an new copy of it. string mutations are that... you get an old string, you mutate it, you get a new string. but you'd have to implement that yourself.)

the idea of download is get the gmail service and this channel. 
are you planning to add more fields to the gmail service struct? answer: i don't think so. then: why do we have a type here? why not use gmail.service for now until we learn more? i think this is type pollution on gmailservice.go:15
```
// GmailService keeps state we need.
type GmailService struct {
	svc *gmail.Service
}
```
we've all been taught to abstract and decouple as much as possible. i take the opposite approach. here we're going to not abstract unless we need to. 

we're gonna stay away from object-oriented patterns here. we're gonna use functions, not methods. we're gonna ask ourselves what data needs functionality. 

i love that download is a function and not a method. 

we may not keep gmailservice. we don't know yet. 
you've defined a type, defined a factory, now you're defining behavior on this type. if we got rid of the type and returned *gmail.Service, that's better than returning a client with methods on it. we think, for now. 

some rules on declaring variables
everything is initialized to its zero-value, unless specified otherwise. 
there's unfortunately 12 ways to declare a variable in go lol. the primary reason is to keep the compiler simple. in order to do anything in column zero, you need a keyword. if you were gonna create a package-level variable, you need var. 

if it's not gonna be set to the zero-value, use `lastDate := "2018/01/01"`. if it is zero-value, use `var pageToken string`
wondering if `var req *gmail.UsersMessagesListCall` is too early. 

```go
	if lastDate == "" {
		log.Println("Retrieving all messages.")
		req = gs.Users.Messages.List("me")
	} else {
		log.Println("Retrieving messages starting on", lastDate)
		req = g.svc.Users.Messages.List("me").Q("after: " + lastDate)
	}
```
work really hard on not doing `else` clauses. try our best to stay away from `else`. here you're trying to set this request variable to one or the other which may be one of the few cases of else. 

so use go's switch. change it to this: 

```go
	switch {
	case lastDate == "":
		log.Println("Retrieving all messages.")
		req = gs.Users.Messages.List("me")
	default:
		log.Println("Retrieving messages starting on", lastDate)
		req = g.svc.Users.Messages.List("me").Q("after: " + lastDate)
	}
```

## move a "temporary" declaration into the API

you've hardcoded lastDate. is that always gonna be hardcoded? answer: no. is that gonna be passed in somewhere? we don't know yet; it's just to help ourselves right now by downloading only a few messages. in the future we're gonna try to download all the emails and probably have some sync where if we've already downloaded a bunch then we download only the new ones, but we don't know yet. 

bill's suggestion: have us move lastDate into the function signature. philosophy: use the compilre to break your API

in main, you can set different values for lastDate (even in tests if you need to validate stuff). 
- i'm not a fan of writing an if clause for something that should never happen. i'd rather the program panic if it should. 

now look how cool this just became. what we have here is a smell that went away because we don't have to pre-declare the variable.

ok, let's talk about pageToken. is that something that should be passed in, too? i know you're experimenting but i'd rather you pass it in and at least this code will be cleaner. 

```go
r, err := req.Do()
```
this is bothering me. actually query and request and result.... we're going to change it around as part of this readability test. so now it's 
```go
	query := gs.Users.Messages.List("me").Q("after: " + lastDate)
	
	if pageToken != "" {
		query.PageToken(pageToken)
	}
	result, err := query.Do()
```

while it's looping through millions of messages, as soon as one is put in, this other goroutine runs on it. 
but it's hidden here. download could just do this 1 thing really well. bring it back and we can do all this concurrency work up there. we don't want these functions to do more than one thing at a time. 

processing the messages. 

```
for _, m := range result.Messages[:6] {
```
why does it look like `[:6]` ? with `[a:b]`, you start at index a, and you go for the length of things you want, and so b is length + a. that's why it's six things with indices 0 to 5. 

what are we getting back from `gs.Users.Messages.List("me").Q("after: " + lastDate)` ? might not be actual emails. so we're gonna call it msgInfo instead (we wondered if msgMetadata was right, or something else)

by not doing it channel-based, you're gonna get better control

always return the zero-value of something

this is in a loop. you're gonna find multiple messages. this is why the channel existed: because of this loop. 

json.MarshalIndent returns a slice of bytes 
Do is returning a map of key-value pairs and we're turning that into a json document 

what we should do is finish this package together. solid. concrete implementations of everything. 