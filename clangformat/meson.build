clang_formatter = find_program('check-formatting')
test(
  'clang formatting check',
  clang_formatter,
  args : [
    '--all'],
  workdir : meson.project_source_root(),
  timeout : 36000)
