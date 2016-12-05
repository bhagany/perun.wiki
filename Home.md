# PR plan

## level 1
- trace only depends on master (submitted)
- task-meta only depends on master (submitted)
- consistent-filterers only depends on master (submitted)

## level 2
- refactor-yaml depends on task-meta
- render-pre-wrap depends on trace and task-meta
- boot-file-meta depends on trace, task-meta and consistent-filterers

## level 3
- merge-filedata depends on boot-file-meta, not because of conflicts, but because of programming logic

## level 4
- content-pipeline depends on refactor-yaml, merge-filedata, and render-pre-wrap

## level 5
- assortment depends on content-pipeline