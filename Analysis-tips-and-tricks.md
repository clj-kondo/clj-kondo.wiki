# Analysis tips and tricks

## Getting the source for usage of a var

Sometimes, you may need to get a source of the form representing the usage of a var,
as reported under `:var-usages` in clj-kondo's analysis results.
The source is not included in the usage map, but you can get it via a few helper functions.

```clojure
(defn var-usages
  "Finds usages of var with given name defined in given namespace.
  Both `the-ns` and `var-name` should be symbols."
  [kondo-analysis the-ns var-name]
  (->> kondo-analysis
       :var-usages
       (filter #(and (= var-name (:name %))
                     (= the-ns (:to %))))))

(defn add-var-usage-source
  [{:keys [row col end-row end-col filename] :as var-usage}]
  (let [file-source (->> filename slurp str/split-lines)
        matching-rows (subvec file-source (dec row) end-row)
        matching-source (if (= 1 (count matching-rows))
                          (subs (first matching-rows) (dec col) (dec end-col))
                          (str/join
                           [(subs (first matching-rows) (dec col))
                            (subs (last matching-rows) 0 (dec end-col))]))]
    (assoc var-usage :source matching-source)))

(defn var-usages-with-sources [kondo-analysis the-ns var-name]
  (let [all-usages (var-usages kondo-analysis the-ns var-name)]
    (map add-var-usage-source all-usages)))
```
