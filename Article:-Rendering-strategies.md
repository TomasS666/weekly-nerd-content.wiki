. Ssr, cs, prerender met brug naar Jamstack, hybrid, pros cons, next nuxt? Of los?

* How CS became popular
* What happened? SSR was kind of the default, why did CS became a hype?

* SSR more control within your reach

* Critical rendering path

* Fastest, prerendered, caching with SW and caching in general, but how it's not always the best choice, especially when you have user specific data, a lot of dynamic data with querying and everything. I learned it's not bad to chose other options, just keep accesibility, SEO, performance, UX etc. in mind and make a choice. If it doesn't serve earth's population, so be it, try to get as far as possible, but it's all about choices based on research.

* Prerendered pages and how I did that myself during PWA

## Checking out CS, SSR and prerendered content in practical examples
So I can talk about it for ages, sometimes I totally get it and then another concept comes along and I'm lost again for a while.
But why don't I show you some practical examples of the different ways to render with popular frameworks like Vue, Next and Nuxt?
I'd like to use the same example in those three frameworks to be able to see how you implement it and then how it impacts performance, maybe SEO and other things.

## Client-side rendering with Vue
Let's start of with Vue. This might as well have been React or any other client-side framework. It's more about the approach.

```javascript 
  data() {
    return {
      countries: null
    };
  },
  created: async function() {
    const { data: countries } = await axios.get(
      "https://api.covid19api.com/countries"
    );

    this.countries = countries.sort(({ Country: a }, { Country: b }) => {
      return a < b ? -1 : 1;
    });
  }
```

Okay, to start of, you might notice it or not and to be honest, this is a very simple super light app so you might not see it, but especially when this gets bigger you can notice a jump in the app from a blank state to the actual rendered content. There is a gap before things get rendered. This gapp exists because you're sending an almost empty document to the browser, then it encounters external script that needs to be loaded and interpreted, then the Javascript has to do it's magic, then it has to fetch the data and then finally it can manipulate the DOM and render out the data.

We can illustrate this in a more easy way. With ctrl + u you can see a website's source code. If you do that with an app / website completely dependent on Vue, the source code would look something like this:

```html 

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="/favicon.ico">
    <title>Covid19API</title>
  <link href="/js/app.js" rel="preload" as="script"><link href="/js/chunk-vendors.js" rel="preload" as="script"></head>
  <body>
    <noscript>
      <strong>We're sorry but hello-world doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  <script type="text/javascript" src="/js/chunk-vendors.js"></script><script type="text/javascript" src="/js/app.js"></script></body>
</html>

```
there is no actual content yet, it's just an almost empty document.


## Nuxt
### Nuxt modes, SPA and universal
Nuxt has two primary rendering modes which are Universal and SPA. A Single Page App mode is still a bit odd to me within the context of Nuxt. Because if you, shortly said, disable SSR and go full-on SPA, what's the benefit of using Nuxt over Vue or React? Well, I read that you have some additional features out of the box which Vue doesn't have for instance. But those are not it's main benefit. I don't know, it just still feels weird, maybe overkill to use Nuxt with SPA mode, but I didn't explore SPA mode fully yet so I might be too fast to judge 

### Nuxt SSR or static target
* When you create a Nuxt project, you can choose between a SSR or a static site target. This means whether you want to Server side render or go fully static.

### Nuxt asyncData
This text / cite is mine. It can be found in the [Meesterproef Repo product bio of Tomas](https://github.com/Ramon96/aria-1920/wiki/Product-Biography-and-refection-Tomas-Stolp#and-then-it-struck-me-i-understood-the-asyncdata-cycle)

I'm using it because the way I wrote it was a little less abstract to myself relative to the docs.

_If you enter a page directly the first time you enter it again and the asyncData method is defined, the data and the logic within there gets handled on the server and send back to the client._

_If however you enter that page via a link, the request is taking place in the client but to our server which does the same actions, sends back the parsed HTML snippet and gets merged with the current state._
_**- Tomas Stolp, 2020**_

This is something I tried to fix in the end, but with two days left we had more to focuss on like bugs, styling details and documentation.

```javascript
<script>
import axios from 'axios'
export default {
  async asyncData () {

    const { data: countries } = await axios.get(
        'https://api.covid19api.com/countries'
    )

    return {
      // Sort countries by destructed Country names
      countries: countries.sort(({ Country: a }, { Country: b }) => {
         return a < b ? -1 : 1;
      });
    }
  }
}
</script>
```

The next step is then to loop through this data in the Vue template like this: 

```javascript
<ul id="example-1">
   <li v-for="country in countries" :key="country.Country.Slug">
     {{ country.Country }}
   </li>
</ul>
```

### Nuxt serverInit
Nuxt also provides a way to handover data 

### Next experiment server side props

According to the Next docs: _`If you export an async function called getServerSideProps from a page, Next.js will pre-render this page on each request using the data returned by getServerSideProps.`_

But they say this with 'SSR' as a headline. Saying pre-rendering on each request is a bit confusing to me, because it seems more like server side rendering at runtime rather than building it once, because for static content you also have the _**getStaticProps** (Static Generation)_ function.

Anyway, so after reading a log of blogs, I am 99% sure getServerSideProps is SSR and not pre rendered. Okay, so we're going with that and within that function I want a list of countries that are involved in the Covid-19 API and then render them out.

Disclaimer: I use axios for it's convenience in the following examples. It's not about packages, tree shaking or whatever. It's more about showing how different frameworks handle these rendering and async data fetching.

I did that like this: 

```javascript

export async function getServerSideProps(context) {
    const { data: countries } = await axios.get(
        'https://api.covid19api.com/countries'
    )
    return {
        props: {
            countries: countries.sort(({ Country: a }, { Country: b }) =>
                a < b ? -1 : 1
            ), // Sort by alphabetical order
        },
    }
}

```


Then later I loop through the countries.
```javascript
      {countries.map(({ Country, Slug }) => {
                        if (Country.includes(term)) {
                            return (
                                <Link
                                    key={Slug}
                                    href="/country/[Slug]"
                                    as={`/country/${Slug}`}
                                >
                                    <li>
                                        <a>{Country}</a>
                                    </li>
                                </Link>
                            )
                        }
                    })}
```

## Some quick test results, Next SSR, Nuxt SSR Universal, Nuxt PR, and Vue client-side rendering
Another disclaimer: these tests are just lighthouse audits. They can help with insights, but these were just quick tests and might not represent the most accurate data. Don't take it too serious, it's just a quick overview.

## Vue
![Vue CSR](https://github.com/TomasS666/weekly-nerd-content/blob/master/images/rendering/Vue.png)

## Nuxt
## SSR
![Nuxt SSR]()
## Prerendered
![static build](https://github.com/TomasS666/weekly-nerd-content/blob/master/images/rendering/nuxt-static%20-build-audit.png)

## Next
## SSR
![next ssr](https://github.com/TomasS666/weekly-nerd-content/blob/master/images/rendering/next-audit.png)

## Conclusion
There is not something that's bad or good without a reference. Whether you use prerendering, SSR, client-side rendering or a mix of both us totally depending on your case. You should carefully think about it, but when you can't decide and we're not talking about a production website, I would suggest just trying it out yourself. You can also read related sources below, but some might be opionated, so in the end, it's all about your decisions.

## References
Jungle, W. T. T. (2020, 5 mei). Behind the Rise of JavaScript Front-end Frameworks. Geraadpleegd van [https://www.welcometothejungle.com/en/articles/btc-javascript-frontend-frameworks](https://www.welcometothejungle.com/en/articles/btc-javascript-frontend-frameworks)  
Wanyoike, M. (2019, 26 september). History of front-end frameworks. Geraadpleegd van https://blog.logrocket.com/history-of-frontend-frameworks/  
[Client-side vs Server-side vs Pre-rendering for Web Apps](https://www.toptal.com/front-end/client-side-vs-server-side-pre-rendering)  
[Isomorphic (Universal) JavaScript](https://medium.com/commencis/isomorphic-universal-javascript-496dc8c4341a)  
[Nuxt - asyncData docs](https://nuxtjs.org/guide/async-data/)  
[Nuxt - data vs asyncData](https://stackoverflow.com/questions/53569137/data-vs-asyncdata-in-nuxt-vue/#answer-53577797)  



## Further Reading
[Behind the Rise of JavaScript Front-end Frameworks](https://www.welcometothejungle.com/en/articles/btc-javascript-frontend-frameworks)  
[Website with blog and portfolio using Vue.js + Nuxt + Markdown](https://nuxt-markdown-blog-starter.netlify.app/blog/blog-using-vue-nuxt-markdown)  
https://hackernoon.com/an-overview-of-server-side-and-isomorphic-async-rendering-hr743bsa


## Own related resources / projects
[Performance SSR at runtime vs serving prerendered file](https://github.com/TomasS666/progressive-web-apps-1920#lighthouse-audits-and-other-performance-related-things)  
[Universal app Nuxt - asyncData ](https://github.com/Ramon96/aria-1920/wiki/Product-Biography-and-refection-Tomas-Stolp#and-then-it-struck-me-i-understood-the-asyncdata-cycle)  