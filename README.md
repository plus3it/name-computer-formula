[![license](https://img.shields.io/github/license/plus3it/name-computer-formula.svg)](./LICENSE)

# name-computer-formula
Cross-platform salt formula to set the computer name of a system.

## Available States

### name-computer

Set the computer name on Windows, or the hostname on Linux. On Linux, it also
updates `/etc/hosts` with the primary IP address and the name.

## Configuration

There are two configuration options:

*   `computername`
*   `pattern`

The `computername`, is read from a salt grain, `name-computer:computername`, or
a pillar key, `name-computer:lookup:computername`.

The `pattern` is read from a pillar key, `name-computer:lookup:pattern`, or a
salt grain, `name-computer:pattern`. The pillar key takes precedence. The
value is a perl-compatible regular expression (PCRE). The `computername` is
tested against the pattern. The default pattern is `.*`, which matches any
value.

The logic flow is as follows:

1.  If the computername grain has a value that matches the pattern, use the
    grain value.
2.  Otherwise, if the computername pillar has a value that matches the pattern,
    use the pillar value.
3.  If neither of those conditions are met, do nothing.

## DNS options

These options apply on Linux only. Set them under `name-computer:lookup` in
pillar.

*   `dns_domain`: appended to the hostname, and used for the DNS records.
*   `nameserver`: if set with `dns_domain`, the formula sends a dynamic DNS
    update to create the forward and reverse records.
*   `skip_forward_nsupdate`: if true, skip the forward record update.
*   `skip_reverse_nsupdate`: if true, skip the reverse record update.
