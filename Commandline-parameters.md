### Commandline parameters

_CRT_ supports currently only a single commandline parameter, where you can specify which data folder you want to use. The data folder is where it place all its data files that can be fetched from its online source, and as this can be a lot of data (+500MB), then maybe in some cases it could be useful to save this somewhere else.

If the path does not exists, it will try and create it.

Parameter examples:
- `--data-root=/mydata/crt`
- `--data-root="D:\My Folder With Spaces\"`