# Legacy nginx/uWSGI Docker configuration

This example does not build from the current checkout: its Dockerfile uses Python
3.7 and copies `requirements.txt` and `requirements_dev.txt`, which are no longer
in the repository. The project now requires Python 3.11 or newer and uses PDM.

For development, use the standard Docker installation described in
[the installation guide](../doc/installation.rst). For production, follow the
manual installation and uWSGI instructions in the same guide.
