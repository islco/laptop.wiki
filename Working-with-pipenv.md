[Pipfile](https://github.com/pypa/pipfile) is a new standard for defining requirements that are installed via pip. With a more robust definition format, Pipfile allows you to specify development and default requirements in one file, avoiding the need to have multiple _requirements.txt_ files. In addition, it provides a way to lock ranges of requirements down to defined versions for the purpose of testing and deployment.

[pipenv](http://pipenv.org) is a tool that wraps a number of Python packaging and dependency components: Pipfile, pip, and virtualenv.

## Installing pipenv
We can do this the easy way:

```
pip install pipenv
```

Or the less easy way but more fun way, start by uninstalling every Python thing you have on your system. Then:

```
brew install python3
ln -s /usr/local/bin/python3 /usr/local/bin/python
ln -s /usr/local/bin/pip3 /usr/local/bin/pip

pip install pipsi
sed -i '' 's@/usr/local/opt/python3/bin/python3.6@'"$HOME"'/.local/venvs/pipsi/bin/python@' `which pipsi`

pipsi install pipenv
pipsi install pew
```

## Installing requirements
To install the requirements for a project, run `pipenv install`. The installation process will first look for _Pipfile.lock_, then _Pipfile_, and finally fall back to converting _requirements.txt_ to a _Pipfile_. Once a _Pipfile_ has been created, pipenv will ignore _requirements.txt_.

## Working with pipenv
pipenv takes care of the management of your virtual environment. You can issue individual commands that execute within the managed environment, or you can use a virtualenvwrapper-like experience with the pipenv shell.

To run an individual command:

```
pipenv run <command>
```

This will initialize the virtual environment, run the command, and deactivate the environment.

If you plan to be working in the environment for some time, you can load a shell within the context:

```
pipenv shell
```

This is essentially equivalent to virtualenvwrapper's `workon` command. Once you are done working, you can close the shell with `exit` or `^d`.