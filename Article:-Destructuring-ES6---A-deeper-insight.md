## Intro 
The past year I've come accross ES6 feature more and more often until I couldn't avoid diving deeper into the feature anymore.
I got the basic understanding of it, very basic, but over time I got the urge to research the feature thoroughly once I had some time left over.
I'm talking about ```destructuring assignments```. 

What was once unknown territory and a little bit of magic, is now something I use on a daily base and it can make things a lot more readable, cleaner and simply more convenient.

## Why destructuring? 
Okay, it's more elegant to me because it's less verbose. But besides that, let me provide you with a simple example to explain what destructioning helps us with:

Let's say you have a object like the following:

```javascript 
const programmer = {
      name: "Tomas",
      age: 24,
      backend_langs: ['PHP', 'NodeJS', 'Python'],
      frontend_langs: ['HTML5', 'CSS3', 'Javascript (ES6^)']
} 
``` 

Now you need a template to output the following:   
```Tomas is 24 years old and knows backend languages like PHP and NodeJS, and frontend languages like CSS3 and Javascript (ES6^)```

Now to start off, with my name and age. I'd usually do something like this: 

```javascript 
const name = programmer.name
const age = programmer.age
```
or

```javascript 
const name = programmer['name']
const age = programmer['age']
```

Okay so we define a const or let for every property we need. If you don't know any better, well this is the sad world I lived in hahaha.
Fortunately I dove into destructuring and I'm here to explain it hopefully in a way that doesn't confuse you as much as it confused me at first.

So you could see destructuring assignments as a syntax to directly extract values out of objects and arrays and assign them to variables [MDN Definition](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

I'll just show you the way: 
Since we're now talking about an object and we just want to acces and assign two different values, you use the curly brackets syntax. Don't worry, hopefully later on it makes sense. 

```javascript 

const {name, age} = programmer
console.log(`${name} is ${age} years old...`)
//OUTPUT: Tomas is 24 years old...
```

Okay, to keep it simple, you see the property you need, it's called name and the other is age. The syntax works like this, you need to define the exact name of that property within the curly braces to be able to assign it. And that is automatically the name of your const variable in this case. 

## Now we do some crazy array destructuring
Okay but then, we have a format where we want only the first 2 backend languages to be displayed, because there could be many, we just want the first 2 in this case, and let's pretend that for the frontend languages we want everything besides the first item (don't ask me why, it's just an example).

To get the first two items of the backend languages, last year, I'd have done something like this:

Okay let's start with the most ugly way, hey we all started somewhere

```javascript
const firstLang = programmer['backend_langs'][0]
const secondLang = programmer['backend_langs'][1]
```

Some months later after the techtrack I figure it would looked more like this to get the desired result:

```javascript
const backend_langs = programmer['backend_langs'].filter((lang, i) => i < 2 )
```

Now with destructuring, first of all to acces the first item of the backend_langs array, we can do something like this:
Disclaimer: sometimes it's overkill, it's again an example

Okay so, we are still talking about an array within an object. So we first have to get into the array to be able to point out the first.

Usually with destructuring, when you are already talking about the array itself, you could do something like this: 

```javascript
const [first_item] = backend_langs // OUTPUT: PHP
```
Notice the regular brackets here because we are talking about extracting the value out of an array. And here it doesn't really matter what you call ```first_item```, you could call it ```little_sh*t``` and it would still work, because we're talking more about the place / index within the array then about accessing a property of an object. So just, quick reminder, for object properties the name matters, for arrays not per se.

But we're talking about an array that's part of the object. So we first need to get to that array, and since we're now talking about an object again at the top level we need to curly bracket syntax.

```javascript
const { backend_langs: [first] } = programmer
```

Okay, so see it like this, we first need to get into the backend_langs and from there we want the first item. Now ```PHP```is assigned as a value to the ```first``` const. Yes, it can be a little confusing, for instance, if you think you got backend_langs assigned now as wel, you're wrong. See it more like a little way of showing how your value is nested, a little blueprint, a little structure. That's how I started to see it. Maybe you think, what is this guy talking about. Then you know the way out right haha.

Okay so stay with me. 

Now we don't want the first item, we want the first two: 

```javascript
const { backend_langs: [first, second] } = programmer
```

So, now imagine this, the second item with the index of 1 is NodeJS, so if you imagine ```['PHP', 'NodeJS']``` and ```[first, second]``` first is now PHP and second is now NodeJS.

Perfect, now we have the first and second item of the array.

Now for two more steps. First we go to the second array, this is a similiar situation, but a little different.
Because now we want everything besides the first item.. Now can we skip items? Oh hell yes. We do that simply with a comma:

```javascript
const { frontend_langs: [, second, third] } = programmer
```

This way we kinda say, hey this comma represents an index I don't want to have. 

Now to skip the first two items, you can do this, you do the math:
```javascript
const { frontend_langs: [,, third] } = programmer
```

Okay but, what if we had 20 coding languages and we wanted to skip the first one?: 

```javascript
const { frontend_langs: [, second, third, fourth, fifth, ... oooh no, let's not do this.
```

Okay, it might still be a little weird of a use case, but it's about the destructuring possibilities.
But if we want to skip the first and then get all the others, don't worry, we have the spread syntax.

We could do it like this: 

```javascript
const { frontend_langs: [, ...the_other_20] } = programmer
```

Now ```the_other_20 ``` is an array itself with all the values in it. But you skipped the first one, so that one is not in it.

Endless possibilities!

Now a last thing. You might be thinking, okay but I accessed the name property and that holds 'Tomas'. But I don't want to call my variable ```name```, I think of it more like a ```firstName``` (but hey, the programmer API just delivered an object with a name prop, not firstName). Usually you'd just give your const a name and then assign the value to it, but as I said, when destructuring an object, you really need to call out the property the way it is and that's your variable name as well. But, ES6 got you covered anyway. If you'd like to acces name and rename it firstName, you can do that like this: 

```javascript
const {name: firstName, age} = programmer

// name is nothing,
// firstName is Tomas
// age is still 24

```

## At last, you could grab them together and make one big destructuring assignment to cover all the above:

```javascript
const programmer = {
  name: "Tomas",
  age: 24,
  backend_langs: ['PHP', 'NodeJS', 'Python'],
  frontend_langs: ['HTML5', 'CSS3', 'Javascript (ES6^)']
}


const {
  name: firstName,
  age,
  backend_langs: [first_BE_lang, second_BE_lang],
  frontend_langs: [, ...other_FE_langs]
} = programmer

console.log(`${firstName} is ${age} years old and knows backend languages like ${first_BE_lang} and ${second_BE_lang}, and frontend languages like ${other_FE_langs.join(', ')} and others.`)
```

Well that was that. A last thing aside this example is the destructuring of parameters.

Say you have an array of programmer objects and you want to map over all the names, you could do that like this:

```javascript
const names = programmers.map(programmer => {
  return programmer.name
})
```

But, come on, we can also destructure this hahaha (not always a good idea, think for yourself)
```javascript
const names = programmers.map(({name}) => name)
```
See, this way we destructure the name property of every array item and return that directly as the value to be within the new array of names.

## Practical examples 
### React side-project
No, React itself has nothing to do with destructuring. This is just a side project of mine with a practical example of destructuring assignments.

So, I started out with this:
```javascript
export async function getServerSideProps (context) {
    const { country: country_param } = context.query
    const { data:[country_data] } = await axios.get(`https://api.covid19api.com/country/${country_param}/status/confirmed/live?from=2020-06-23T00:00:00Z&to=2020-06-24T00:00:00Z`)
    console.log('Country', country_data)

    return {
        props: {
            country_data,
        }
    }
}
```

Okay and now we use that data in action to render it. 

Hey, check it out, we can even use destructuring for params. That's insane right? 

```javascript
export default function Country ({ country_data: { Country, Cases } }) {
 
    return (
       <main>
         <h1>{Country} has {Cases} cases of covid-19</h1>
       </main>
    )
}
```

But, hold on, we're not there yet. Okay, we expect country_data to hold Country and Cases, but what if country_data is a unexpected value or absence of a value? What if the API is down? What if ```Cases``` turned into ```cases``` for instance? Then your program crashes. Because we destructure what we expect, but we don't have a fallback for when we get the unexpected.
Of course, there are multiple ways in multiple places to validate the data you're retrieving and to check if it's not a bad, empty or different response.
For instance: 

1. Handle errors with .catch in a try catch for instance
2. You could check the response code
3. Etc. etc. 

But I'm aiming for something different. Because we're talking about destructuring and not error handling in general. 
There might be better places and ways to cover this, but this is just a mere example of fallbacks within destructuring. 

So here we could use default values, for when the actual property is not accessible: 
```javascript
export default function Country({
    country_data: { Country = 'Your default', Cases = 'No cases' },
```

That's it for now, I hope you've got a basic understanding of destructuring. I got off on the wrong foot, got a first wrong impression which kinda made it magic for a long time before I had time to dive in and find out it's not that hard at all, and it's really useful.

## Further reading and resources
[MDN Definition](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)  
[Rename & Destructure Variables in ES6](https://wesbos.com/destructuring-renaming)  
[Understanding Destructuring, Rest Parameters, and Spread Syntax in JavaScript](https://www.digitalocean.com/community/tutorials/understanding-destructuring-rest-parameters-and-spread-syntax-in-javascript#:~:text=Destructuring%20is%20used%20to%20create,an%20indefinite%20number%20of%20values.)  
[Rest parameters and spread syntax](https://javascript.info/rest-parameters-spread)  