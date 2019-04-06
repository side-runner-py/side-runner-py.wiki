### Regenerate uuid in the `.side` file

* This vim script regenerates uuid, you can use this when you copy `.side` file manually.
* This is a bit (or very?) slow.
* This will NOT destroy id references.

#### for json

```
function! RegenUuidJson() abort
  for n in range(a:firstline, a:lastline)
    let line = getline(n)
    if line =~ '"id":'
      let olduuid = substitute(line, '\(^.*"id": "\)\([A-Za-z0-9-]*\)\(".*$\)', '\2', '')
      let newuuid = trim(system('uuidgen'))
      silent execute '%s/'.olduuid.'/'.newuuid.'/g'
    endif
  endfor
endfunction
command! -nargs=0 -range=% RegenUuidJson :<line1>,<line2>call RegenUuidJson()
```

#### for yaml

```
function! RegenUuidYaml() abort
  for n in range(a:firstline, a:lastline)
    let line = getline(n)
    if line =~ 'id: '
      let olduuid = substitute(line, '\(^.*id: [''"]\?\)\([A-Za-z0-9-]*\)\([''"]\?.*$\)', '\2', '')
      let newuuid = trim(system('uuidgen'))
      silent execute '%s/'.olduuid.'/'.newuuid.'/g'
    endif
  endfor
endfunction
command! -nargs=0 -range=% RegenUuidYaml :<line1>,<line2>call RegenUuidYaml()
```