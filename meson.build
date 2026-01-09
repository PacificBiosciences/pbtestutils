project(
    'PBTESTUTILS',
    [],
    version: '26.0.99',
    license: 'BSD-3',
    meson_version: '>= 0.58.0',
)

#########
# Tests #
#########

subdir('clangformat')
subdir('cram')

###################
# Dependency info #
###################

if (not meson.is_subproject())
    import('pkgconfig').generate(
        version: meson.project_version(),
        name: 'pbtestutils',
        filebase: 'pbtestutils',
        description: 'PacBio clang-format bundle.',
    )
endif

pbtestutils_dep = declare_dependency(version: meson.project_version())
