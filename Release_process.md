In the following, we describe the osc release process (thanks to Adrian, who
told me how he rolled out osc releases in the past).

Prepare the osc git tree:
* update NEWS file
* set \_\_version\_\_ in core.py and commit
* append "git" to the previously set version string and commit
* create an annotated tag for the commit, which was created in the second step (git tag -a ...)
* push the changes (including the tag)

Update the openSUSE:Tools/osc package:
* update the _service file (tar_scm's "version" and "revision" parameters)
* run "osc service disabledrun"
* create a changes entry etc. and commit

Update the devel:tools:scm/osc package:
* update the _service file (tar_scm's "versionprefix")

If within the next few days no major bugs are reported, the openSUSE:Tools/osc
package is submitted to openSUSE:Factory. Moreover, if no major bugs are reported in
the next two weeks, a maintenance update is created for all released openSUSE versions.

# Releasing to pypi
```
zypper install git python3-twine
git clone https://github.com/openSUSE/osc.git
cd osc
python3 setup.py sdist
read -s -p "Enter your pypi password: " TWINE_PASSWORD
twine upload --username=<USER> --password="$TWINE_PASSWORD" dist/osc-*.tar.gz
```
