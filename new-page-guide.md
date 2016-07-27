# Adding a new page to the docs

This guide will cover how to create a new page in the docs and how to structure said new page.

## Creating the markdown file

The documentation is based on a node.js express app. This has multiple routings set in `app/index.js`

```
app.get('/', getIndexRoute);
app.get('/docs/:category/:page?', getDocsRoute);
app.get('/login', getLoginRoute);
app.post('/login', postLoginRoute);
app.get('/register', getRegisterRoute);
```

You'll note that for the `/docs` path we pass in :category and :page as request params. This allows us to have the structure of the `/docs` directory dictate the routing of the URL.

If you take a look at the rest-api directory you'll note the file names match the URL.

![](/assets/Screen Shot 2016-07-27 at 14.46.00.png)

So you have the following URL's

```
// loads the index markdown file
docs/rest-api

// and the rest
docs/rest-api/event-booking
docs/rest-api/service-booking
// etc etc
```

This also has the benifit of being able to organise the menu as you like.

the menu can be editied in \`templates\/components\/menu.twig\` for the rest API we can create the static template like so.

\`\`\`

&lt;li&gt;&lt;span&gt;&lt;i class="fa fa-fw fa-terminal"&gt;&nbsp;&lt;\/i&gt;REST API&lt;\/span&gt; &lt;ul&gt; &lt;li&gt;&lt;a href="docs\/rest-api"&gt;Overview&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/authentication"&gt;Authentication&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/service-booking"&gt;Service Booking Guide&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/event-booking"&gt;Event Booking Guide&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/queuing"&gt;Queueing System&lt;\/a&gt;&lt;\/li&gt; &lt;!-- &lt;li&gt;&lt;a href="docs\/rest-api\/checkout"&gt;Checkout&lt;\/a&gt;&lt;\/li&gt; --&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/permissions"&gt;Permissions&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href="docs\/rest-api\/sso"&gt;Single Sign On&lt;\/a&gt;&lt;\/li&gt; &lt;!-- &lt;li&gt;&lt;a href=""&gt;Packages and Bulk Purchases&lt;\/a&gt;&lt;\/li&gt; &lt;li&gt;&lt;a href=""&gt;Discounts&lt;\/a&gt;&lt;\/li&gt; --&gt; &lt;li&gt;&lt;a href="http:\/\/apidocs.bookingbug.com\/" target="\_blank"&gt;API Reference&lt;\/a&gt;&lt;\/li&gt;

\`\`\`

## page structure and code examples

