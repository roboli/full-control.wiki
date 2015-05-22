### Controls

Everything, well almost everything is a control. A page, a navbar, a button, a textbox, etc., etc. The difference is when you create any of these controls as a stand alone component or as a child inside the body of another control, which is a component.

#### Components

 You can create all controls as a component, for example:

```clojure
(defpage home [cursor owner] ...)

```

Or create a navbar:

```clojure
(defnavbar main-menu [cursor owner opts] ...)

```

As you may guess, to create a control as a component you call its macro form as **def**__*name-of-control*__. And you must remember to include it in your namespace. Like this:

```clojure
(ns my-example.core
  (:require [full-control.core :as fc :refer-macros [defpage defrow]]))

(defpage home [cursor owner] ...)  

(defrow my-row [cursor owner opts] ...)

```

So what about the body? The body is just a resemblance of Om's, or better said, React's Life Cycle Protocols.

```clojure

(defpage home [cursor owner]
  (init-state [] ...)
  (will-mount [] ...)
  (did-mount [] ...)
  (should-update [next-props next-state] ...)
  (will-receive-props [next-props] ...)
  (will-update [next-props next-state] ...)
  (did-update [prev-props prev-state] ...)
  (render-state [state] ...)
  (display-name [] ...)
  (will-unmount [] ...))

```

#### Children

Other way to create controls is inside a component:

```clojure

(defpage home [cursor owner]
  (render-state [_]
                (p "This a paragraph.")
                (btn "A button")))

```

Here we create two controls, a paragraph, using the tag "p" and a button, using the tag "btn". So what it appears to be a function is just a tag. To create a control we use the following syntax:

```
(tag attributes body)
```

A `tag` is what a tag is in Om or React, an a (anchor),  p (paragraph), div, button, table, etc., etc., with additional tags like btn, that is, a button with its class attribute set to bootstrap's "btn btn-default" class names. The `attributes` is just a map which contains just that, attributes for the tag in cuestion, can be the class-name or the on-click attribute. Other special attributes exists and their use is to define the appearence or behavior of the tag. Finally we have the `body` and it can be a tag or many more tags.

To give behavior to a btn we write:

```clojure
(btn {:on-click #(js/alert "Hello!")} "Greet")
```

Of course there are many, many more tags. And full-control tries to make use of all of them. Just as in HTML, some tags make sense depending their position in a document. So some tags are only available were they have a meaning. For this to work, there is a hierarchy.

#### Hierarchy

TODO
