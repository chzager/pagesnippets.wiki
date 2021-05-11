Non-ps elements and non-ps attributes within a snippet may contain placeholders. These will be replaced by variable values on production.

Placeholders are enclosed in double curly brackets (e.g. `{{my-value}}`).

> ### Example:
> #### Snippet:
> ```xml
> <?xml version="1.0" encoding="utf-8" standalone="yes"?>
> <ps:pagesnippets xmlns:ps="https://github.com/Suppenhuhn79/pagesnippets">
>   <ps:snippet name="customer">
>     <div class="customer" data-cusnumber="{{customer.number}}">
>       <div>{{customer.name.salutation}} {{customer.name.last-name}}</div>
>     </div>
>   </ps:snippet>
> </ps:pagesnippets>
> ```
> #### Script:
> ```javascript
> var variables = {
>   "customer": {
>     "number": 12345,
>     "name": {
>       "salutation": "Mr.",
>       "first-name": "Bob",
>       "last-name": "Miller"
>     }
>   }
> };
> document.body.appendChild(pageSnippets.customer.produce(this, variables));
> ```
> #### Results in:
> ```html
> <div class="customer" data-cusnumber="12345">
>   <div>Mr. Miller</div>
> </div>
> ```
