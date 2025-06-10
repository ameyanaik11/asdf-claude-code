<div align="center">

# asdf-claude-code [![Build](https://github.com/ameyanaik11/asdf-claude-code/actions/workflows/build.yml/badge.svg)](https://github.com/ameyanaik11/asdf-claude-code/actions/workflows/build.yml) [![Lint](https://github.com/ameyanaik11/asdf-claude-code/actions/workflows/lint.yml/badge.svg)](https://github.com/ameyanaik11/asdf-claude-code/actions/workflows/lint.yml)

[claude-code](https://docs.anthropic.com/en/docs/claude-code/overview) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add claude-code
# or
asdf plugin add claude-code https://github.com/ameyanaik11/asdf-claude-code.git
```

claude-code:

```shell
# Show all installable versions
asdf list-all claude-code

# Install specific version
asdf install claude-code latest

# Set a version globally (on your ~/.tool-versions file)
asdf global claude-code latest

# Now claude-code commands are available
claude --help
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/ameyanaik11/asdf-claude-code/graphs/contributors)!

# License

See [LICENSE](LICENSE) © [Ameya Naik](https://github.com/ameyanaik11/)
