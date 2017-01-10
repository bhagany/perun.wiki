# PR plan

## level 1
- trace only depends on master (merged #117)
- task-meta only depends on master (merged #116)
- consistent-filterers only depends on master (merged #119)

## level 2
- refactor-yaml depends on task-meta (merged #121)
- render-pre-wrap depends on trace and task-meta (merged #122)
- boot-file-meta depends on trace, task-meta and consistent-filterers (merged #123)
  - Question about how to deal with requiring `boot` in `io.perun.core`. The problem arises when a project doesn't depend on `boot` itself, and then executes a fn in a pod, and the fn's namespace requires `io.perun.core`. The pod can't find `boot.core`, and so, boom. Options:
    - Make projects depend on `boot`
    - Add `boot` to pod dependencies when pod namespaces require `io.perun.core`
    - Split the `boot`-using parts of `io.perun.core` into a separate namespace, and don't require that namespace from a pod
    - Something else?

## level 3
- merge-filedata depends on boot-file-meta, not because of conflicts, but because of programming logic (merged #131)

## level 4
- content-pipeline depends on refactor-yaml, merge-filedata, and render-pre-wrap (submitted #132)
  - Accidentally fixes #77
  - Makes #105 easy to implement yourself
  - writeup: https://github.com/bhagany/perun/wiki/Content-pipeline

## level 5
- fileset-invictus depends on content-pipeline
  - Fix #99
  - writeup: https://github.com/bhagany/perun/wiki/Fileset-Invictus

## level 6
- assortment depends on fileset-invictus
- static depends on fileset-invictus
  - requested in #55

## level 6a
- namespaced-meta depends on content-pipeline, but it would be convenient to have level 6 merged first

## level 7
- tags depends on assortment
  - requested in #27
- paginate depends on assortment
  - requested in #63