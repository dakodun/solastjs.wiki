I'm using this page to make note of certain choices I made relating to coding style in an effort to maintain a consistent style across the entire _solastjs_ source (more as a reminder to myself alongside a record of my reasoning).

**Internal Elements**  
Use an underscore ' _ ' and not a hash ' # ' to declare internal fields and methods  
> Initially I used private elements (created with the hash '#' prefix) to differentiate between class fields and methods which are part of the internal structure (or required additional logic when getting or setting) and those that are meant to be accessed via the public API.
> 
> After subclassing a _solastjs_ library class to make slight behavioural modifications I found myself having to essentially rewrite large chunks of existing code because it was declared privately in the base class and thus wasn't inherited. JavaScript doesn't have protected fields which would have alleviated this specific problem, but ultimately I only used private elements to differentiate between fields and methods that should be used directly outside the class, and not to obscure or prevent access entirely.
> 
> Instead I wanted a way to say "you shouldn't need to use this directly, but if you do then do so carefully", not dictate the library's use. (There are also considerations when it comes to debugging.)