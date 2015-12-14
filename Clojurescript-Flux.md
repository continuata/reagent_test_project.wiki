### What's wrong with just using an atom?

So there's been lots of movement towards CLJS for React-style web applications.
Reagent is particularly minimalist and easy to develop reactive components in, but what about actions?

The Facebook Flux Architecture requires a dispatcher to handle sending actions to a store and to enforce a unidirectional data flow in the app. Dereferencing a local atom or even one in a "store", isn't quite enough.

### CLJS Flux proposal

I therefore propose a simple and easy-to-use implementation of a dispatcher and listeners for our stores.

```clojure
; src/cljs/test-project/actions.cljs
(ns test-project.actions)

(def dispatcher (atom {}))
(def actions (atom {}))

(defn emit [action data]
  (swap! dispatcher #(merge {:action action} data)))

(defn register [action callback]
  (swap! actions conj {action callback}))

(add-watch dispatcher :watcher
  (fn [key atom old-state new-state]
    (if-let [action (get @actions (:action new-state))]
      (action new-state))))
```

To use this we simply register actions with callback functions from our stores like this:

```clojure
; src/cljs/test-project/store.cljs
(ns test-project.store
  (:require [reagent.core :as reagent :refer [atom]]
            [test-project.actions :as actions]))

(def app-title (atom "Test Project"))

(defn update-title [data]
  (reset! app-title (:value data)))

(actions/register :update-title update-title)
```

To emit an action from a component or store, we can something like this
```clojure
; src/cljs/test-project/pages/home.cljs
(ns test-project.pages.home
  (:require [reagent.core :as reagent :refer [atom]]
            [test-project.store :refer [app-title]]
            [test-project.actions :as actions]))

(defn update-text [evt]
  (actions/emit :update-title {:value (-> evt .-target .-value)}))

(defn home-page []
  [:div [:h2 "Welcome to " @app-title]
    [:div [:a {:href "/about"} "go to about page"]]
    [:div "change title:"
      [:input {:value @app-title :on-change update-text}]]])
```