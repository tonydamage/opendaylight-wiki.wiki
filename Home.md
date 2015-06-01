This repo is just WIP repository to ease migration of contents from Opendaylight Wiki
to asciidoc format. Converted result should serve only as basis for asciidoc documentation
in OpenDaylight Doc project.

## Checkout-ing wiki using git
To get contents of wiki (which is stored at master branch) I use https://github.com/moy/Git-Mediawiki/wiki

After building mw-to-git tooling, Wiki is check-out using

````shell
git clone mediawiki::https://wiki.opendaylight.org 
````

Note that this checkout takes long, since it replays whole wiki history
in order to create commit history.

## Conversion to Asciidoc

For initial conversion following snippet is used:

````shell
#!/bin/sh
#!/bin/sh
git checkout master
mkdir .tmp
cp *.mw .tmp
git checkout asciidoc
for f in .tmp/*.mw; do
  NAME=$(basename $f .mw)
  echo "Page Name:" $NAME
  FQN=$(echo $NAME | tr ":" "/" | sed "s/%2F/\\//")
  echo "Proposed Path:" $FQN
  mkdir -p "$(dirname "$FQN")"
  pandoc -f mediawiki -t asciidoc --atx-headers $f > "$FQN.adoc"
  rm $f
  git add "$FQN.adoc"
done
rm -rf .tmp
````

Note that this conversion may loose some formatting and is only as help
tool not to replacement of writing and editing asciidoc.