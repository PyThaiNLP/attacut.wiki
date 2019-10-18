# Release Procedure

1. Check all tests passed
2. Bump the version with a reasonable semantic
```
$ bumpversion [major|minor|patch]
```
3. Publish the pre-released package using
```
$ ./scripts/dev/publish.sh <tag-name>
```
4. Install the pre-released package and verify whether everything works on [this notebook](https://colab.research.google.com/drive/1ToGF8LPn_OGLiBSGj14-E4r68r9Q2GCY#scrollTo=5brvbih6H2vy). Don't forget to use `--pre` and `--upgrade` for `pip`.
5. If everything is good, bump the version again and publish it.
```
$ bumpversion release
```
6. Push tags to Github.
```
$ git push && git push --tags
```