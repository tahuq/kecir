# kecir

Email subaddress finder CLI: kecir goes through an export of customer addresses and shows which of them are one person wearing several tags.

kecir groups plus aliases in contact lists and is written in Perl

## Further pages

- USAGE.md, the command reference
- DESIGN.md, how grouping rules were chosen

## Background

A shop offers one discount per customer, and the same buyer registers as `kim+a`, `kim+b` and `k.i.m` to collect three. The opposite mistake also costs money: merging two real people because a provider treats dots as significant.

## Usage

```sh
kecir group subscribers.txt
```

As a module:

```perl
use Aliro;
my @clusters = Aliro->new(rules => 'providers.conf')->cluster(\@addresses);
printf "%d clusters\n", scalar @clusters;
```

It leaves with 0 if every address is unique, 10 if aliases were grouped, and 20 if the list was unreadable.

## Behaviour worth knowing

- Some hosts use a hyphen as the tag separator, so `+` is not universal.
- Dot removal applies only to providers listed as ignoring dots.
- A leading plus with nothing before it is not a tag and is left as typed.
- Two domains can deliver into one mailbox, which `providers.conf` can declare.

## Installation

```sh
perl Makefile.PL && make && make install
```

Perl 5.34 with core modules only.

## Switches

| Switch | Result |
|---|---|
| `--csv-column 3` | read addresses from that column |
| `--merge-only` | print just the clusters with two or more members |
| `--canonical` | output one representative per cluster |
| `--explain` | name the rule that joined each pair |

## Gaps

Forwarding services that mint random aliases cannot be linked, since nothing in the text connects them.

## Contributing

New provider rules need a public statement from that provider about how it delivers. Guesses are declined.

## Notes on subaddressing

The tag is the part between the separator and the at sign. Delivery ignores it, yet filters on the receiving side can sort by it, which is why people use it to trace who sold their address. Some web forms reject the plus character although the standard permits it. Stripping tags before sending mail defeats the owner's filters, so canonical forms belong in comparison only. Company servers vary and may treat tagged addresses as unknown recipients.

## A grouped list

```
cluster 1 (3)  kim@post.example  kim+shop@post.example  k.im@post.example
               joined by: tag, dots
cluster 2 (2)  ops-alerts@list.example  ops@list.example
               joined by: hyphen tag
kept apart     j.doe@corp.internal  jdoe@corp.internal   (dots significant)
3 clusters from 11 addresses
```

## Verification

Address sets with known owners are kept in `t/`, along with the grouping each must yield. A false merge counts as a worse failure than a missed one and blocks a release.

## Decisions

When no rule covers a domain, kecir strips the plus tag and nothing else, the most conservative reading. Stored data is never rewritten; clusters are a report for a human to act on. Members are sorted alphabetically inside each cluster and clusters by size, so two runs over one export can be compared directly.

## Releases

- 1.2: hyphen tags and domain equivalence.
