# PR plan

## level 1
- trace only depends on master (merged https://github.com/hashobject/perun/pull/117)
- task-meta only depends on master (merged https://github.com/hashobject/perun/pull/116)
- consistent-filterers only depends on master (merged https://github.com/hashobject/perun/pull/119)

## level 2
- refactor-yaml depends on task-meta (merged https://github.com/hashobject/perun/pull/121)
- render-pre-wrap depends on trace and task-meta (merged https://github.com/hashobject/perun/pull/122)
- boot-file-meta depends on trace, task-meta and consistent-filterers (merged https://github.com/hashobject/perun/pull/123)
  - Question about how to deal with requiring `boot` in `io.perun.core`. The problem arises when a project doesn't depend on `boot` itself, and then executes a fn in a pod, and the fn's namespace requires `io.perun.core`. The pod can't find `boot.core`, and so, boom. Options:
    - Make projects depend on `boot`
    - Add `boot` to pod dependencies when pod namespaces require `io.perun.core`
    - Split the `boot`-using parts of `io.perun.core` into a separate namespace, and don't require that namespace from a pod
    - Something else?

## level 3
- merge-filedata depends on boot-file-meta, not because of conflicts, but because of programming logic (merged https://github.com/hashobject/perun/pull/131)

## level 4
- content-pipeline depends on refactor-yaml, merge-filedata, and render-pre-wrap (merged https://github.com/hashobject/perun/pull/132)
  - Accidentally fixes #77
  - writeup: https://github.com/bhagany/perun/wiki/Content-pipeline

## level 5
- fileset-invictus depends on content-pipeline (merged https://github.com/hashobject/perun/pull/138)
  - Fix #99
  - writeup: https://github.com/bhagany/perun/wiki/Fileset-Invictus

## level 6
- tags depends on fileset-invictus (submitted https://github.com/hashobject/perun/pull/140)
  - requested in #27
- static depends on fileset-invictus (submitted https://github.com/hashobject/perun/pull/142)
  - requested in #55
- paginate depends on fileset-invictus (submitted https://github.com/hashobject/perun/pull/141)
  - requested in #63
- markdown-asunder depends on fileset-invictus (submitted https://github.com/hashobject/perun/pull/143)
  - Makes #105 easy to implement yourself, obsoletes #106
  - fixes #133

## level 7
- namespaced-meta can wait, I guess