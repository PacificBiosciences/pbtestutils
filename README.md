This repository does not work as a soft-linked subproject.

If you add this repository as a subproject dependency,
the `clang formatting check` test will be added automatically.

If you want to access the `cram` script for meson tests,
please use `subproject('pbtestutils').get_variable('cram_script')`
