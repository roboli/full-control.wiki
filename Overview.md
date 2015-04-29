## Overview

### Controls

Every thing, well almost everything is a control. A page, a navbar, a button, a textbox, etc., etc. The difference is when you create any of these controls as a stand alone component or as a child inside the body of another control, which is a component.

#### Components

 You can create all controls as a component, for example:

```clojure
(defpage home [cursor owner] ...)

```

Or create a navbar:

```clojure
(defnavbar main-menu [cursor owner opts] ...)

```

As you may guess, to create a control as a component you call its macro form as **def_name-of-control_**. And you must remember to include it in your namespace. Like this:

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
  (render [] ...)
  (render-state [state] ...)
  (display-name [] ...)
  (will-unmount [] ...))

```

### Children

TODO