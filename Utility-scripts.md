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

    with open(sys.argv[-1], 'w') as f:
        yaml.dump(d, f, allow_unicode=True)


if __name__ == '__main__':
    run()
```

### Yaml `.side` file formatter

* This rearranges keys
* This clears `targets` value in commands (optional)

```python
#!/bin/env python
import sys
import yaml
import argparse
from collections import OrderedDict


def reorder(project, clear_targets=None):
    project_items = ['id', 'name', 'version', 'url', 'urls', 'plugins', 'suites', 'tests']
    suite_items = ['id', 'name', 'parallel', 'persistSession', 'timeout', 'tests']
    test_items = ['id', 'name', 'commands']
    command_items = ['id', 'command', 'target', 'value', 'comment', 'targets']
    ordered_project = OrderedDict()
    ordered_suites = []
    ordered_tests = []

    for suite in project.get('suites', []):
        ordered_suite = OrderedDict()
        for item in suite_items:
            ordered_suite[item] = suite.pop(item)
        ordered_suite.update(suite)
        ordered_suites.append(ordered_suite)

    for test in project.get('tests', []):
        ordered_test = OrderedDict()
        for item in test_items:
            if item != 'commands':
                ordered_test[item] = test.pop(item)

        ordered_commands = []
        for command in test.pop('commands', []):
            ordered_command = OrderedDict()
            for citem in command_items:
                ordered_command[citem] = command.pop(citem)
                if citem == 'targets' and clear_targets:
                    ordered_command[citem] = []
            ordered_command.update(command)
            ordered_commands.append(ordered_command)
        ordered_test['commands'] = ordered_commands

        ordered_test.update(test)
        ordered_tests.append(ordered_test)

    for item in project_items:
        if item == 'suites':
            ordered_project[item] = ordered_suites
            project.pop(item)
        elif item == 'tests':
            ordered_project[item] = ordered_tests
            project.pop(item)
        else:
            ordered_project[item] = project.pop(item)
    ordered_project.update(project)

    return ordered_project


def run(c):
    mapping_tag = yaml.resolver.BaseResolver.DEFAULT_MAPPING_TAG

    def represent_odict(dumper, instance):
        return dumper.represent_mapping(mapping_tag, instance.items())

    yaml.add_representer(OrderedDict, represent_odict)

    with open(c.inputfile) as f:
        d = yaml.load(f)

    reordered = reorder(d, c.clear_targets)

    if c.stdout:
        yaml.dump(reordered, sys.stdout, allow_unicode=True)
    elif c.outputfile is not None:
        with open(c.outputfile, 'w') as f:
            yaml.dump(reordered, f, allow_unicode=True)
    else:
        with open(c.inputfile, 'w') as f:
            yaml.dump(reordered, f, allow_unicode=True)


if __name__ == '__main__':
    p = argparse.ArgumentParser()
    p.add_argument('--clear-targets', dest='clear_targets', action='store_true')
    p.add_argument('--stdout', dest='stdout', action='store_true')
    p.add_argument('inputfile')
    p.add_argument('outputfile', nargs='?')
    c = p.parse_args()

    run(c)
```