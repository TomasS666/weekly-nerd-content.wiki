## Intro 
The past year I've come accross ES6 feature more and more often until I couldn't avoid diving deeper into the feature anymore.
I got the basic understanding of it, very basic, but over time I got the urge to research the feature thoroughly once I had some time left over.
I'm talking about ```destructuring assignments```. 

What was once unknown territory and a little bit of magic, is now something I use on a daily base and it can make things a lot more readable, cleaner and simply more convenient.

## Why destructuring? 
* More elegant
*

## Objects 

## Arrays 
### First item
### Rest / spread 
### Skip item 

## Nested destructuring
## Rename

## Param destructuring 
### Functions, so also callbacks for map, filter, reduce

## Handling of undefined values? try catch? Default value? 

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

```javascript
export default function Country ({ country_data: { Country, Cases } }) {
 
    return (
        <main>
       <h1>{Country} has {Cases} cases of covid-19</h1>
       {/* <h2>Message is: {msg}</h2> */}
       </main>
    )
}
```

But, hold on, we're not there yet. Okay, we expect country_data to hold Country and Cases, but what if country_data is a unexpected value or absence of a value? What if the API is down? What if ```Cases``` turned into ```cases``` for instance? Then your program crashes.

