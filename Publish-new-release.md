1. Check the version in 
   - `jtop/__init__.py`
   - `docs/source/conf.py`
2. Push from `master` and check all is built without errors
3. Release a new [tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) will automatically generate a new version

```
git tag -a <VERSION> -m <MESSAGE>
```