# Alex's thoughts
The part that I did best was the presentation, if that counts. I didn't have time to implement the Markov chain, so the webpage itself isn't all that impressive. I'm glad that I could make my idea work in spite of the problems.

There were numerous problems. I couldn't import any libraries, despite my best efforts, and had to compile the whole dependency tree into one file with my code to use a library. JS seemed really unpleasant compared to python and the C family. Also, CSS is still pretty tricky for me. Not to mention that I think HTML is super boring, which is why I wasn't willing to give up on my idea and make something boring with it.

The API search terms here may look ugly, but getting this to work was actually the easiest nontrivial part of the project. I like this function. There were some tickmarks in it that had to be removed here for github markdown stuff.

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

# Nate's Thoughts:
I had a lot of fun with P0, there were some frustrating moments during the development, but I persevered through them and at the end of the day I'm a better coder for it. I had issues with indexing into the JSON array initially but I eventually figured out how to do it. I also had some problems 
formatting the text on the page in a manner that I was pleased with in CSS, but I eventually figured that out as well. At then end of the day, I'm happy that I could get the page to look the way I wanted and that I was able to implement the API effectively.

Something I did well: Style the page using CSS

Something I could improve upon: Working on my HTML formatting

Something I am proud of: Id say I'm most proud my my JavaScript code and how clean it looks, here is a small portion of it

```
//Get the films with the character in them
            if(result.results[0].films != ''){ //If the character stars in any of the movies
                info = document.createElement('li');
                info.innerHTML = "Films:";
                info.setAttribute("style", "list-style-type: none;"); //Takes away the bullet point for a nicer look
                filmData.appendChild(info);

                for(let i=0;i < result.results[0].films.length; i++){ //Iterate through the list of films and add them to the filmInfo list
                    res1 = fetch(result.results[0].films[i])
                    .then((value1) => {
                        return value1.json();
                    })
                    .then((result1) => { 
                            info = document.createElement('li');
                            info.innerHTML = result1.title;
                            filmData.appendChild(info);
                    });
                }
            }
            else{ //If the character does NOT star in any of the movies
                info = document.createElement('li');
                info.innerHTML = "This character does not appear in any films"
                filmData.appendChild(info);
            }
```
# Charles' Thoughts
Something i did well: I managed to build a pretty modern design for my project and i am proud about that.

Something i am proud of: I am proud of how i was able to communicate with my team and collaborate. I was also able to get some ideas about my project from my team and overall it was a great team experience. I had thought the project would be hard to complete but i was able to get it done in time for presentation.

The piece of code i am most proud of is my API fetch: 
```
const API = "https://api.tvmaze.com/seasons/1/episodes";
{
 fetch(API)
      .then((res) => res.json())
      .then((json) => {
        this.setState({
          items: json,
          DataisLoaded: true,
        });
      });
}
```
With this code, i was able to get any point of data i wanted by simply changing a few parameters in the API link. I was also able to use catch method to detect any errors from the endpoint and display a message in its place that our user can interpret. 

# Group Retrospective
We coordinate decently well, asking each other clarifying questions. We have been known to help each other with technical blockers. We have the patience to learn new skills.