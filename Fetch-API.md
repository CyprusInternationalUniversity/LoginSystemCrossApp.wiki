The Fetch API provides an interface for fetching resources (including across the network). It will seem familiar to anyone who has used [ XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest), but the new API provides a more powerful and flexible feature set.

# Concepts and usage

Fetch provides a generic definition of [Request](https://developer.mozilla.org/en-US/docs/Web/API/Request) and [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) objects (and other things involved with network requests). This will allow them to be used wherever they are needed in the future, whether it’s for service workers, Cache API and other similar things that handle or modify requests and responses, or any kind of use case that might require you to generate your own responses programmatically.

It also provides a definition for related concepts such as CORS and the HTTP origin header semantics, supplanting their separate definitions elsewhere.

For making a request and fetching a resource, use the [WindowOrWorkerGlobalScope.fetch()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch) method. It is implemented in multiple interfaces, specifically [Window](https://developer.mozilla.org/en-US/docs/Web/API/Window) and [WorkerGlobalScope](https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope). This makes it available in pretty much any context you might want to fetch resources in.

`The fetch()` method takes one mandatory argument, the path to the resource you want to fetch. It returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/API/Promise) that resolves to the Response to that request, whether it is successful or not. You can also optionally pass in an `init` options object as the second argument (see [Request](https://developer.mozilla.org/en-US/docs/Web/API/Request)).

Once a [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) is retrieved, there are a number of methods available to define what the body content is and how it should be handled.

You can create a request and response directly using the [Request()](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request) and [Response()](https://developer.mozilla.org/en-US/docs/Web/API/Response/Response) constructors, but you are unlikely to do this directly. Instead, these are more likely to be created as results of other API actions (for example, [FetchEvent.respondWith()](https://developer.mozilla.org/en-US/docs/Web/API/FetchEvent/respondWith) from service workers).

# Aborting a fetch

Browsers have started to add experimental support for the [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) and [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) interfaces (aka The Abort API), which allow operations like Fetch and XHR to be aborted if they have not already completed. See the interface pages for more details.


# Fetch Interfaces

[WindowOrWorkerGlobalScope.fetch()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch)
The `fetch()` method used to fetch a resource.


[Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers)

Represents response/request headers, allowing you to query them and take different actions depending on the results.


[Request](https://developer.mozilla.org/en-US/docs/Web/API/Request)

Represents a resource request.



[Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)

Represents the response to a request.


# Fetch mixin

[Body](https://developer.mozilla.org/en-US/docs/Web/API/Body)

Provides methods relating to the body of the response/request, allowing you to declare what its content type is and how it should be handled.









