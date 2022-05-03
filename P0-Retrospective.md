# Alex's thoughts
The part that I did best was the presentation, if that counts. I didn't have time to implement the Markov chain, so the webpage itself isn't all that impressive. I'm glad that I could make my idea work in spite of the problems.

There were numerous problems. I couldn't import any libraries, despite my best efforts, and had to compile the whole dependency tree into one file with my code to use a library. JS really is as bad as I've heard; I don't like fighting it on every line when I've already got perfectly good languages. Also, CSS is still pretty tricky for me. Not to mention that I think HTML is super boring, which is why I wasn't willing to give up on my idea and make something boring with it.

The API search terms here may look ugly to you, but getting this to work was actually the easiest part of the project. I like this function. There were some tickmarks in it that had to be removed here for github markdown stuff.

```// Given an arbitrary string, tries to produce the title of a wikipedia article (like a search bar)
async function getTitle(entry)
{
	let fetchRes = await fetch(https://en.wikipedia.org/w/api.php?action=query&list=search&prop=info&inprop=url&utf8=&format=json&origin=*&srlimit=1&srsearch=${entry});
	let parsedFetchRes = await fetchRes.json();
	console.log(parsedFetchRes.query.search[0].title);
	return parsedFetchRes.query.search[0].title;
}
```

# Kathryn's Thoughts:

Something I did well:  I believe that I was able to communicate my issues well.  I had some learning curves because 
of some new material, but I feel much more comfortable because I was able to reach out and ask questions.

Something I could do better:  Asking the right question is the key to debugging and finding out what you need to 
fix any code.  Asking questions is okay, since I am learning new material, but I learned that after I get some 
more experience, asking myself the right question and doing research is going to be the key for any job or task 
I want to complete.  I felt a little lost with bits, and I want to work on feeling less flustered, and simply 
just try to ask the right question, and answer that question.  If I keep plugging away at questions and remain 
calm, I should be able to eventually complete my task.

I am most proud of this piece of my JavaScript code.  I am most proud of this because I think that this is where
I learned the most.  

```
async function getInfo() {
    //text input a value into the query selector
   let pokemon = document.querySelector('#textInput').value;
   //fetch the website
   let res = await fetch(`https://pokeapi.co/api/v2/pokemon/${pokemon}`);
   //translate to json
   let parsedRes = await res.json();
   //let the selector refer to the id, myDIV
   let myDiv = document.querySelector('#myDiv');
   //clearing the Div to an empty string.
   myDiv.innerHTML = "";
```
