### Json to Yaml

```bash
python -c "import sys,json,yaml; yaml.dump(json.loads(sys.stdin.read()), sys.stdout, allow_unicode=True)"
```

### Regenerate uuid in the `.side` file

* This vim script regenerates uuid, you can use this when you copy `.side` file manually.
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

```python
import sys
import yaml
from uuid import uuid4
from collections import OrderedDict


def regenerate_uuid(side_dict):
    suites_tests_list = [s['tests'] for s in side_dict['suites']]

    def _resolv_refer(old_uuid, new_uuid):
        for suites_tests in suites_tests_list:
            for idx, test_id in enumerate(suites_tests):
                if test_id == old_uuid:
                    suites_tests[idx] = new_uuid

    def _(tree):
        if isinstance(tree, list):
            for elem in tree:
                _(elem)
        if isinstance(tree, dict):
            for k, v in tree.items():
                if isinstance(k, str) and isinstance(v, str) and k == 'id':
                    new_uuid = str(uuid4())
                    old_uuid = tree[k]
                    tree[k] = new_uuid
                    _resolv_refer(old_uuid, new_uuid)
                else:
                    _(v)

    _(side_dict)


def run():
    mapping_tag = yaml.resolver.BaseResolver.DEFAULT_MAPPING_TAG

    def construct_odict(loader, node):
        return OrderedDict(loader.construct_pairs(node))

    def represent_odict(dumper, instance):
        return dumper.represent_mapping(mapping_tag, instance.items())

    yaml.add_representer(OrderedDict, represent_odict)
    yaml.add_constructor(mapping_tag, construct_odict)

    with open(sys.argv[1]) as f:
        d = yaml.load(f)

    regenerate_uuid(d)

    with open(sys.argv[2 if len(sys.argv) > 2 else 1], 'w') as f:
        yaml.dump(d, f, allow_unicode=True)


if __name__ == '__main__':
    run()
```