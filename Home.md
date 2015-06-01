This repo is just WIP repository to ease migration of contents from Opendaylight Wiki
to asciidoc format. Converted result should serve only as basis for asciidoc documentation
in OpenDaylight Doc project.

== Checkout-ing wiki using git
To get contents of wiki (which is stored at master branch) I use https://github.com/moy/Git-Mediawiki/wiki

== Conversion to Asciidoc

For initial conversion following snippet is used:

````shell
#!/bin/sh

for f in *.mw; do
  NAME=$(basename $f .mw)
  echo "Page Name:" $NAME
  FQN=$(echo $NAME | tr ":" "/" | sed "s/%2F/\\//")
  echo "Proposed Path:" $FQN
  mkdir -p "$(dirname "$FQN")"
  pandoc -f mediawiki -t asciidoc --atx-headers $f > "$FQN.adoc"
  git rm $f
  git add "$FQN.adoc"
done

````

Note that this conversion may loose some formatting and is only as help
tool not to replacement of writing and editing asciidoc.