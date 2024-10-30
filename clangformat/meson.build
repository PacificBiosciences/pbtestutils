clang_formatter = find_program('check-formatting')
test(
  'clang-formatting-check',
  clang_formatter,
  args : [
    meson.global_source_root()
  ],
  timeout : 36000)
