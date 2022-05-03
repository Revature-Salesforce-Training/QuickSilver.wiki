# Alex's thoughts
It was fortunate that someone made a library for the very difficult task of parsing html that was cowritten by millions of unorganized people.
The API search terms here may look ugly to you, but getting this to work was actually the easiest part of the project. I like this function.
`// Given an arbitrary string, tries to produce the title of a wikipedia article (like a search bar)`
`async function getTitle(entry)`
`{`
	`let fetchRes = await fetch(`https://en.wikipedia.org/w/api.php?action=query&list=search&prop=info&inprop=url&utf8=&format=json&origin=*&srlimit=1&srsearch=${entry}`);`
	`let parsedFetchRes = await fetchRes.json();`
	`console.log(parsedFetchRes.query.search[0].title);`
	`return parsedFetchRes.query.search[0].title;`
`}`
There were numerous problems. I couldn't import any libraries, despite my best efforts, and had to compile the whole dependency tree into one file with my code to use a library. JS really is as bad as I've heard; I don't like fighting it on every line when I've already got perfectly good languages. Also, CSS is still pretty tricky for me. Not to mention that I think HTML is super boring, which is why I wasn't willing to give up on my idea and make something boring with it.