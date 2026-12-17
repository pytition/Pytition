# Contribute to Pytition

## Translations

You can help with translations.
The best way to do so is via our weblate hosted by Framasoft: https://weblate.framasoft.org/projects/pytition/pytitions/
Contact me by opening an issue or by sending a private e-mail if you want to contribute by translating the project
in a language you know and have any issue with weblate (for instance your language is not available). I can help.

## Open a Pull Request

Please don't hesitate to open a Pull Request if you have a fix for one of the [issues](https://github.com/pytition/pytition/issues).

## Report bugs or give new enhancements/feature ideas

Don't hesitate to open new [issues](https://github.com/pytition/pytition/issues) with your reports or remarks.

## Install a development environment

### Manual install (recommended for production)

See https://pytition.readthedocs.io/en/latest/installation.html#manual-installation-recommended-for-production

### With docker-compose

See https://pytition.readthedocs.io/en/latest/installation.html#installation-via-docker-recommended-for-development

### With a script (not recommended)

The setup script below installs the development dependencies with PDM and prepares the SQLite database and development superuser. Review it before running it, because it creates a superuser and may install operating-system packages on Debian-based systems:

```bash
./dev/dev_setup.sh
```

If you do not want to run the script, install the dependencies with `pdm install --dev` and perform the remaining initialization steps manually.


## Run tests

It uses coverage to evaluate tests coverage.
```
pdm run coverage run pytition/manage.py test petition
pdm run coverage report -m
```
Add `docker-compose exec web` before each command to use it with docker.
