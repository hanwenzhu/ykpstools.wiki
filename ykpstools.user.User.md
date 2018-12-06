# `ykpstools.user.User`
`ykpstools.User` is enough to refer to it. Don't get tricked by the title. ;)

It is a class that stores user information and handy functions, mostly related to login or authorization.

It works by having a `User.session` attribute as an instance of `requests.models.Session`, storing all the login cookies.

## Initialization arguments
```
username=None: str, user's username, defaults to load or prompt,
password=None: str, user's password, defaults to load or prompt,
load=True: bool, try load username and password from local AutoAuth,
prompt=False: bool, prompt for username and password if can't load,
session_args=(): tuple, arguments for requests.Session,
session_kwargs={}: dict, keyword arguments for requests.Session.
```

## Attributes
`ykpstools.user.User.session`: an instance of `requests.models.Session`, storing all the login cookies. Arguments can be passed in for its initialization through `session_args` and `session_kwargs`.

`ykpstools.user.User.username`: str, stores username. For students, the format usually is something like `s12345`.

`ykpstools.user.User.password`: str, stores password. `username` and `password` are used for login functions.

`username` and `password` are determined through [initialization arguments](#initialization-arguments) `load` and `prompt`, in such a way:
```python
if load:
    if prompt:
        try:
            load username and password
        except:
            prompt for username and password
    else:
        load username and password
else:
    if prompt:
        prompt for username and password
    else:
        raise ykpstools.exceptions.GetUsernamePasswordError
```
In the code above, `load username and password` tries to load the username and password from local `usr.dat` of [![yu-george](https://avatars1.githubusercontent.com/u/7471824?s=20&v=4) yu-george / **AutoAuth-YKPS**](https://github.com/yu-george/AutoAuth-YKPS). `prompt for username and password` tries to `input` username and `getpass.getpass` for password.

#### `property`s (almost same as attributes)

`ykpstools.user.User.IP`: str, gets IPv4 address in Local Area Network (LAN), in the format of `123.123.123.123`.

`ykpstools.user.User.MAC`: str, gets MAC address of network card, in the format of `60:30:D4:00:00:00`.