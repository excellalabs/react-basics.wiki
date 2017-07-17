# Redux reasoning
The main pressures that led to the creation of redux were the following:

* Application state can easily get out of sync if one portion of your app is, for instance, pulling and storing user data separately from another portion of the app -- sometimes even in two different parts of the same page
* Data operations sometimes end up leaving data in weird states -- when two or more changes are made to application state in such a way that one of them can succeed and another fail, this can leave your application in limbo
* The different manners that application state can change often get spread out​ throughout your app -- sometimes things change state in unexpected ways when your assumptions about how your data can change are not all collected in one place

Redux solves these problems by requiring your application state to be change only through pure functions, by passing in a limited set of actions.  Simply put, application state cannot be modified, only replaced, and only in a predifined set of ways. This is important, becase it means that all changes to application state are atomic.  Changes made by an action only get commited to state if all portions of the operation succeed.  In addition, if you structure your data correctly, application data can never get out of sync.  Specifically, in order to get this last benefit, you need to normalize your data.

# Data normalization
​​One important aspect in redux is what is called [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth).  This means that there should only be one place in your entire application where each kind of model lives.  Let's say, for example, that you have a number of models:

* User - links to a number of blog posts
* Blog post - links to one author and a number of comments
* Comment - links to one blog post, the user that was the author, and a list of responses

If you retreive a blog post from the server, you may get data that looks like this: ​​[denormalized.json](https://gist.githubusercontent.com/kgroat/b9b558e624803497e6f649aa9d783dbf/raw/0be9d1e65d119fbbe78c9fb636fe3a383f5d7a6c/denormalized.json)

​Let's look at what an example of that same data, but normalized: [normalized.json​](https://gist.githubusercontent.com/kgroat/e7c79de5086172bb90244cb06dfc3cc1/raw/86ffd216a08d848cfdc766685050342dba2632d0/normalized.json)

Notice that the normalized data is much more human readable and understandable.  It's much flatter, and you can see what data structures reference other data structures.  It tells you what things are similar, and what things are different.  In addition, there is one big benefit from all of your ​​users living in one place, your blog posts living in one place, and your comments living in one place.  That is: if a user's data changes, for instance, you don't have to update it in every blog post and comment that references it, you only update it in the user portion of your state.  This is what is meant by "single source of truth".

You can use tools like ​[normalizr​](https://github.com/paularmstrong/normalizr) to help normalize and denormalize your ​data.  It allows you to take the data, strucuted as it appears in your database, coming from your API and translate it into a form that is easier to place into your **normalized redux state**.  It also allows you denormalize your normalized data back into its original form.  Your components and containers will end up seeing the **denormalized** data by sending your normalized data through your query methods, which then use services to denormalize it according to your normalizr schema.

# Actions
Actions are the set of ways that your application set can change.  Each action's state modifications will, by definition, be atomic.  In the models listed above, if you retreive a blog post from the server and save it to state: you will not only get the blog post, but also the users and comments committed in the same operation.  There is no risk of your users or comments not being loaded when you load a blog post.

It is also important to normalize your data in your actions.  You don't want to leave data normalization up to your, components, containers, or thunks.  Data should be normalized in your services, and those service normalizers should be consumed by your actions.  In this manner, data can be destructured outside of your reducers, so that your reducers and components remain simple.

​
# Thunks
​The [redux-thunk​​](https://github.com/gaearon/redux-thunk) middleware is useful for asychronous updates to your applicaiton state.  Specifically, it **inverts control** of when actions are dispatched to the redux store.  For an in-depth explanation of why you would want something like this, see [this stackoverflow answer](https://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559).

In a nutshell, a thunk is just a function that has a single parameter.  That parameter is the `dispatch()` function of your redux store.  In this way, you can perform asynchronous actions, such as making an ajax request, and only dispatching an action once the data is retreived.  It is important to allow the actions you dispatch to perform the normalization of the data, so that they can be consumed not only by your thunks, but also by your containers, which consume and push data in its denormalized form.

# Queries
Given the example models above, let's say you wanted to have a container for displaying a blog post in its entirety: The post itself, the author profile, the comments, and the commenters.  Rather than pulling all of these peices and making sense of them up inside of your container, you can instead make reusable functions that do the job for you.

* Starting with a comment query, it will pull a comment by id, and automatially link the user
  * The comment query may will up being recursive, in order to handle comments in response to other comments
* Your blog post query will pull the post itself, but consume the comment query to pull the associated comments
* You can also have a user profile query -- for pulling the user specifically in the case of viewing their profile, where you want to list their blog posts
  * This query will not consume the blog post query, just as the blog post and comment queries would not consume the user profile query -- because the user profile does not care about the comments on each blog post, just the post itself​