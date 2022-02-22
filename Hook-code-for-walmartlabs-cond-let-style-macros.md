At our company, we use a `cond-let` style macro similar to one here: https://github.com/walmartlabs/cond-let .

It is similar to https://github.com/Engelberg/better-cond and the hook implementation [here](https://github.com/Engelberg/better-cond/blob/master/resources/clj-kondo.exports/better-cond/better-cond/better_cond/core.clj).

Our implementation is called `cond-xlet` and is designed for ClojureScript and JS ecosystem where Promises are extensively used:
```clojure
(defmacro cond-xlet
  "An alternative to `clojure.core/cond` where instead of a test/expression pair,
  it is possible to also have:
  :let []
  standard let binding vector pair
  :plet []
  promesa.core/let binding vector pair - uses Promises, chops up stack traces
  :pplet []
  promesa.core/plet binding vector pair -  uses Promises, chops up stack traces
  :do form
  unconditionally evals `form`, useful for printf style debugging or logging
  :pdo form
  unconditionally evals `form` and waits for any returning Promise to resolve
  :return-if form
  unconditionally evals `form` and short circuits with the return value if the
  value is truthy.
  Try to use :let if you know that a function call result is synchronous."
  [& clauses]
  (cond
    (empty? clauses)
    nil

    (not (even? (count clauses)))
    (throw (ex-info (str `cond-xlet " requires an even number of forms")
                    {:form &form
                     :meta (meta &form)}))

    :else
    (let [[test expr-or-binding-form & more-clauses] clauses]
      (cond
        (= :let test) `(let ~expr-or-binding-form (cond-xlet ~@more-clauses))
        (= :plet test) `(p/let ~expr-or-binding-form (cond-xlet ~@more-clauses))
        (= :pplet test) `(p/plet ~expr-or-binding-form (cond-xlet ~@more-clauses))
        (= :do test) `(when true ~expr-or-binding-form (cond-xlet ~@more-clauses))
        (= :pdo test) `(p/let [~'_ ~expr-or-binding-form] (cond-xlet ~@more-clauses))
        (= :return-if test) `(if-let [x# ~expr-or-binding-form]
                               x#
                               (cond-xlet ~@more-clauses))
        ;; standard case
        :else `(if ~test
                 ~expr-or-binding-form
                 (cond-xlet ~@more-clauses))))))
```

The corresponding hook code is:
```clojure

(ns hooks.cond-xlet
  (:require [clj-kondo.hooks-api :as api]))

(defn unroll [[a b] xs]
  (cond
    (and (nil? a) (nil? b))
    (api/token-node 'nil)

    (contains? #{:let :plet :pplet} (:k a))
    (api/list-node (list (api/token-node 'let)
                         b
                         (unroll (take 2 xs) (drop 2 xs))))

    (contains? #{:do :pdo} (:k a))
    (api/list-node (list (api/token-node 'when)
                         (api/token-node 'true)
                         b
                         (unroll (take 2 xs) (drop 2 xs))))
    (contains? #{:return-if} (:k a))
    (let [sym (gensym "cond-xlet-return-if-val-")]
      (api/list-node (list (api/token-node 'if-let)
                           (api/vector-node [(api/token-node sym) b])
                           (api/token-node sym)
                           (unroll (take 2 xs) (drop 2 xs)))))

    :else
    (api/list-node (list (api/token-node 'if)
                         a
                         b
                         (unroll (take 2 xs) (drop 2 xs))))))

(defn cond-xlet [{:keys [node]}]
  (let [pairs (rest (:children node))
        ret (unroll (take 2 pairs) (drop 2 pairs))]
    ;(println (api/sexpr ret))
    {:node ret}))
```