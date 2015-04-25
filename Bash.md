### Bash

Bash is available in all modern systems. Bash has also evolved with
new syntax that fixs many of the word splitting and substitution problems.

#### Compound command
All modern systems have bash, which is a reasinably

http://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html#index-_005b_005b

http://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html

# Show examples from code with links to the code

Waffling on options. Opt for long options (--assumeyes instead of -y)

[[]]

/dev/tcp

$x if "0" need != 0 test

math

patterns

if ! command

builtins and adding builtins


#!/bin/sh
cat > 1.sh <<EOF
trap 'echo should not get here' EXIT
. ./2.sh
trap - EXIT
echo OK
EOF
cat > 2.sh <<EOF
dd of=/dev/null
EOF
cat 1.sh | bash -x

Always use "if" form.  Too many shortcuts is complicated in bash ([[ foo ]] && d)

Boolean always x= or x=1
    is_running=
    if [[ $VMState == running ]]; then
        is_running=1
    fi

Could simplify with

    not_running=${VMState#running}

if ! [[ ]]; useful

if (( ))

loops
always quote variables in cases where they might be word split. Just a good
habit to stay into
Use parameter s

You can nest quotes in command subsitution like this:

cd "$(dirname "$0")"

Use of perl for complicated stuff is better:

host_version=$(perl -e 'print((`VBoxManage --version` =~ /^([\d\.]+)/)[0])')

set -e where possible; exception to "if" rule is "|| true"

yum remove -y -q $rpms || true
