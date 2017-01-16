If `content-pipeline` was the "tick", then this PR is the "tock".  Whereas the focus of `content-pipeline` was to favor manipulating the contents of files over tracking metadata, here the focus in on file extension and location over metadata. Also, I split these changes into two PR's because while `content-pipeline` is backwards compatible, this PR is not (don't worry, the api changes are minor). The goals here are:

- Increase the range of things 3rd party tasks can do without perun's knowledge, ie. move, rename or create files
- Resolve coupling between `slug`, `permalink`, and `canonical-url` (#99)
- Stop relying on too-general metadata (ie. `:has-content`) for filtering

My jumping off point for these changes was my discomfort with the path-related tasks, primarily `slug`, `permalink` and `canonical-url`. As #99 suggests, the coupling between them is not ideal. The thing that first got to me was that it's possible to end up with inconsistencies between these values. But more than that, the values that these tasks set are functions of values that perun already knows\*. It occurred to me that if perun were to use a file's location in the fileset as the source of truth for these derived values, then the coupling problem melts away. In fact, in many cases, the need to use these tasks at all goes away.

Rather than setting path-related values in metadata the first time perun visits a file, this PR instead automatically sets them when metadata is accessed. This guarantees that the values are consistent with the location of the files they were retrieved from. In addition, the `base` task and the `add-filedata` helper function are now obsolete, so `base` is a pass-thru and outputs a deprecation warning. One consequence of removing `add-filedata` is that perun no longer automatically sets the `:mime-type` and `:file-type` metadata keys. These weren't used by perun itself, and in case anybody relied on them, I made a new `mime-type` task for setting these keys.

For flexibility, I added the `:doc-root` key to the global metadata. Where `:out-dir` is the part you want in the front of `:path`, `:doc-root` is the part you _don't_ want in the `:permalink` and `:canonical-url`.  Its value will almost always be the same as `:out-dir`, but in cases where you'd like to output to subdirectories of your document root, it's helpful to distinguish between the two.  `:doc-root` defaults to `"public"`, just like `:out-dir`.

In the interest of backward compatibility, I kept the semantics of `slug` and `permalink` the same. The difference is that now, these tasks move files rather than setting metadata. Also, because all files implicitly have a `:slug` and a `:permalink` by virtue of having a `:path`, running these tasks is no longer a prerequisite for other tasks. The only reason to use them is to move files, and any other task that moves files (like `sift`) will have exactly the same effect. I considered modifying the `canonical-url` task to move files as well, but moving a file given a new `:canonical-url` doesn't have any advantages over doing so with a new `:permalink`, so I deprecated `canonical-url` in the same manner as `base`. All files will still implicitly have `:canonical-url` if a `:base-url` is set in global metadata.

To further enhance perun's composability with 3rd parties, I have added an `extensions` parameter to every task I could. This allowed me to remove the `:has-content` key, defaulting to `identity` for all filterers instead. This means that, by default, any 3rd party task can create files that go on to participate in perun's tasks, in the same manner as files that perun created. For example, let's say you already had a task that produced an HTML file, and want to continue to use this task with perun. You can do something like this, and your custom HTML will be picked up by perun by default:

```clojure
(deftask build
  (comp (p/markdown)
        (your-custom-html-task) ;; <-- produces a file with no perun metadata attached
        (p/render :renderer 'your-ns/wrap-content) ;; <-- wraps the output of `markdown` AND `your-custom-html-task`
        ))
```

In addition to these changes, I did some general tightening up of the code. If you have questions about some choices I made, feel free to ask. I am happy to explain my reasoning, and to change when it's wrong or undesired.

### Summary of backwards incompatible changes
- if you relied on `:mime-type` or `:file-type`, the new `mime-type` task should be added to your pipeline
- if your `:out-dir` is something other than `"public"`, you'll probably want to set `:doc-root` in global metadata
- if you've written filters that are supposed to select non-HTML files, you'll have to add an `extensions` parameter that includes those files
- the `permalink-fn` and `slug-fn` functions now have the same signature, and they take two parameters - `global-meta`, and the metadata for the entry.

\* `:slug` is a function of `:path`, `:permalink` is a function of `:path` and `:out-dir`\*\*, and `:canonical-url` is a function of `:base-url` and `:permalink`.

\*\* `:permalink` _used_ to be a function of `:out-dir`, but this PR makes it a function of the new `:doc-root` global metadata.